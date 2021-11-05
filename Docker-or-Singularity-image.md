You can use Docker/Singularity image instead of [creating the environment by conda](https://github.com/koido/MENTR#software-and-libraries).

Even though you use the image, you have to download [external resources](https://github.com/koido/MENTR#external-resources) on your own.

## Docker

```bash
version="v1.0.0"
# interactive mode
docker run -it --name mentr_it mkoido/mentr:${version}
# After analysis,
# docker rm mentr_it
```

This image is created using [Dockerfile](https://github.com/koido/MENTR/blob/main/Dockerfile) and deposited to [Docker Hub](https://hub.docker.com/repository/docker/mkoido/mentr).

## Singularity

```bash
version="v1.0.0"
singularity pull MENTR.${version}.sif docker//mkoido/mentr:${version}
```