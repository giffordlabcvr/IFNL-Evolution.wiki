How Docker-Based GLUE Works
===========================

**IFNL-Evolution** is built using GLUE.

GLUE is packaged into two Docker images:

-   **[`cvrbioinformatics/gluetools-mysql`](https://hub.docker.com/repository/docker/cvrbioinformatics/gluetools-mysql/general)[](https://hub.docker.com/repository/docker/cvrbioinformatics/gluetools-mysql/general)**

```
docker pull cvrbioinformatics/gluetools-mysql:latest
```

Create and start the container:

```
docker run --detach --name gluetools-mysql cvrbioinformatics/gluetools-mysql:latest
```

> **Note**\
> The container was started in detached mode and will run in the background as a daemon. This provides GLUE with persistent database storage between sessions.

### 3\. Install the IFNL-Evolution Project

Install the pre-built IFNL-Evolution dataset into the `gluetools-mysql` container:

```
docker exec gluetools-mysql installGlueProject.sh ifnl_evolution
```
### 4\. Start a GLUE Shell Session

Pull the `gluetools` image:

```
docker pull cvrbioinformatics/gluetools:latest
```

Start a `gluetools` container and link it to the `gluetools-mysql` container:

```
docker run --rm -it --name gluetools --link gluetools-mysql cvrbioinformatics/gluetools:latest
```

You will enter an interactive GLUE shell session:

```
Mode path: /
Option load-save-path: /opt/gluetools/projects/exampleProject
GLUE>

```
You should see the `ifnl_evolution` project when you list projects:

```
Mode path: /
GLUE> list project 
+======+====================================+
| name |            description             |
+======+====================================+
| ifnl | GLUE project for interferon Lambda |
+======+====================================+
Projects found: 1
```







