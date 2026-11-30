# smks-docker-hdp — A Hadoop Cluster in Docker (2017)

> **Archived / historical project.** Built in **April–May 2017**, before managed cloud
> data platforms (Dataproc, EMR, Databricks) became the default. It's kept here as a record
> of the Hadoop era and of my early work with Docker. It is not maintained and won't build
> as-is today (see [Status in 2026](#status-in-2026)).

## Why this existed

In 2017, if you wanted to learn or test the Hadoop ecosystem you usually had two options. You could
stand up a fleet of VMs or bare-metal nodes, or you could use a single-node "sandbox" that hid how
the services behaved across machines. Docker was still new: Compose v3 and **Docker Swarm mode**
had only just shipped (Docker 1.13 / 17.03).

This project uses Docker to run a **real multi-node Hortonworks Data Platform (HDP) cluster
managed by Apache Ambari** on a laptop. It can also be spread across several hosts with Docker
Swarm. You get a cluster you can rebuild and throw away, with no VMs.

It started as a fork of [randerzander/docker-hdp](https://github.com/randerzander/docker-hdp) (2016).
I extended it to:

- **Run across multiple hosts with Docker Swarm.** Ambari and Postgres are pinned to specific Swarm
  nodes, datanodes (`dn0`, `dn1`) run on others, and everything talks over an external overlay
  network (`hdfs`).
- **Keep data between restarts.** Postgres data and HDFS directories live in host volumes, and the
  `*-resume.yml` compose files restart a cluster that was already installed without reinstalling it.
- **Offer MySQL as well as Postgres** as the backing database for Ambari, Hive, Oozie and Ranger.
- **Publish prebuilt images** (`sarath4mec/node`, `sarath4mec/ambari-server-psql`, `sarath4mec/postgres`, …)
  so later runs skip the long build.
- **Add an end-to-end [sanity check](sanity-check.md)** that loads logs into HDFS and builds Hive
  wordcount tables.

## Stack (the Hadoop era, frozen in time)

| Layer | Version |
|---|---|
| Base OS | CentOS 6 |
| Cluster manager | Apache Ambari 2.5.0.3 |
| Distribution | Hortonworks HDP 2.6.0.3 |
| Metadata DB | PostgreSQL or MySQL |
| Orchestration | Docker Compose v3, Docker Swarm mode |

The `node` image has every HDP package installed ahead of time, so Ambari installs quickly:
HDFS, YARN, MapReduce2, ZooKeeper, Hive/LLAP, HBase + Phoenix, Spark + Livy, Kafka, Storm,
Pig, Oozie, Falcon, Ranger, Zeppelin, Druid, Superset, Ambari Metrics, Log Search and SmartSense.

## Architecture

```
                ┌─────────────────────── docker network: dev / hdfs (overlay) ──────────────────────┐
                │                                                                                   │
 localhost:8080 │  ┌──────────────────┐     ┌─────────────────────┐     ┌──────────┐  ┌──────────┐  │
 ───────────────┼─▶│ ambari-server.dev│◀────│ ambari-agent (node) │ ... │  dn0.dev │  │  dn1.dev │  │
                │  └────────┬─────────┘     └─────────────────────┘     └──────────┘  └──────────┘  │
                │           │ JDBC                    HDFS · YARN · Hive · HBase · Spark · Kafka ...  │
                │  ┌────────▼─────────┐                                                             │
                │  │ postgres.dev /   │  ambari, hive, oozie, ranger DBs (password: dev)            │
                │  │ mysql.dev        │                                                             │
                │  └──────────────────┘                                                             │
                └───────────────────────────────────────────────────────────────────────────────────┘
```

- **`ambari-server`**: CentOS 6 with Ambari Server, already set up against `postgres.dev`.
- **`node`**: CentOS 6 with the Ambari agent and every HDP package. On start it registers itself
  with `ambari-server.dev`, so no SSH keys are needed. The same image serves as master or worker.
- **`postgres` / `mysql`**: Ambari's DDL plus the Hive, Oozie and Ranger databases, created when the
  container starts.
- **Ambari Blueprints** (`examples/blueprints` + `examples/hostgroups`) set up the whole cluster
  from JSON. There's no clicking through the install wizard.

## Repository layout

```
containers/
  ambari-server-psql/   Ambari Server backed by Postgres
  ambari-server-mysql/  Ambari Server backed by MySQL
  node/                 Ambari agent + every HDP package (master or worker)
  postgres/             Postgres with Ambari/Hive/Oozie/Ranger init scripts
  mysql/                MySQL with init scripts
examples/
  compose-psql/         single-, multi-container and Swarm compose files (+ *-resume variants)
  compose-mysql/        multi-container compose files on MySQL
  blueprints/           Ambari blueprints: single, multi, HBase/Phoenix, LLAP, Storm/Kafka
  hostgroups/           cluster-creation templates that map hosts to blueprint groups
submit-blueprint.sh     registers a blueprint + HDP repo with Ambari and creates the cluster
sanity-check.md         HDFS + Hive smoke test
.env                    repo URLs, versions and build args
```

## How it was run (2017)

**1. Build the images** (versions and repo URLs come from `.env`):

```bash
docker-compose -f examples/compose-psql/multi-container-build.yml build
```

**2a. Start on a single host:**

```bash
docker-compose -f examples/compose-psql/single-container-start.yml up     # 1 HDP node
docker-compose -f examples/compose-psql/multi-container-start.yml up      # dn0 + dn1
```

**2b. Or start across several hosts with Docker Swarm:**

```bash
docker swarm init                                   # on the manager
docker network create -d overlay --attachable hdfs
docker stack deploy -c examples/compose-psql/swarm-psql-ambari-container.yml hdp
docker-compose -f examples/compose-psql/swarm-dn0-container.yml up -d   # on each worker host
docker-compose -f examples/compose-psql/swarm-dn1-container.yml up -d
```

Use the matching `*-resume.yml` files to bring an installed cluster back up.

**3. Install the cluster from a blueprint.** Ambari is at `http://localhost:8080` (admin/admin):

```bash
sh submit-blueprint.sh multi-container examples/blueprints/multi-container.json
```

To capture a cluster you built by hand as a blueprint:

```bash
curl --user admin:admin -H 'X-Requested-By:admin' \
  'localhost:8080/api/v1/clusters/dev?format=blueprint' > examples/blueprints/my-cluster.json
```

**4. Smoke-test it** with [sanity-check.md](sanity-check.md).

### Notes from the time

- The `node` containers ran with `privileged: true` because Ambari relies heavily on `su`, which
  Docker on Linux restricts.
- If HDFS got stuck in SafeMode, Compose was usually reusing old containers. Clear them with
  `docker-compose -f <file> rm` first.
- Hadoop web UIs link to hostnames, so add them to `/etc/hosts`:
  `127.0.0.1 ambari-server.dev dn0.dev dn1.dev master0.dev`
- I gave Docker about 7 cores and 14 GB of RAM. With less, regenerate blueprints from Ambari's
  recommendations.

## Status in 2026

This won't build today without changes:

- **CentOS 6 is end-of-life.** Its yum mirrors moved to `vault.centos.org`.
- **The Hortonworks public repos (`public-repo-1.hortonworks.com`) have been behind a Cloudera
  subscription since 2021.** HDP was merged into Cloudera CDP.
- The prebuilt `sarath4mec/*` images on Docker Hub, if they're still there, are the only way to run it unchanged.

The ideas outlived the stack: a cluster you can rebuild and throw away, configuration as code with
Blueprints, and persistent volumes separate from containers. The same pattern runs today on
Kubernetes and managed services such as Dataproc and EMR.

## Credits

Original `docker-hdp` by [Randy Gelhausen](https://github.com/randerzander). Swarm,
persistence, MySQL support, resume workflows and the sanity checks by
[sarath-mec](https://github.com/sarath-mec), 2017.

> The `screenshots/image-2020*.png` files are unrelated. They were uploaded in December 2020 to
> host images for a separate Google Cloud DLP write-up.
