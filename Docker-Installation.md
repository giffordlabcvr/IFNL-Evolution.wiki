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