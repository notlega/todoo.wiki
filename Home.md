# Todoo's Wiki Page

## Table of Contents

- [Building the Docker image](#building-the-docker-image)
- [Running the Docker image](#running-the-docker-image)

## Building the Docker image

To build the Docker image, run the following command:

```bash
docker build -t todo:latest .
```

The command above builds a Docker image with the tag `todo:latest` using the `Dockerfile` in the current working directory

## Running the Docker image

To run the docker image we built in the previous section, run the following command:

```bash
docker run --name todo -p 80:3000 -p 3000:3000 todo:latest
```

This runs the `todo:latest` image with the name `todo`

Port 3000 is also exposed to external ports 3000 and 80

This allows the container to be accessed using the links below:

- [http://localhost:3000](http://localhost:3000)
- [http://localhost](http://localhost)
- [http://127.0.0.1:3000](http://127.0.0.1:3000)
- [http://127.0.0.1](http://127.0.0.1)

To stop the container, open a new terminal and run the following command:

```bash
docker stop todo
```

This stops the container named `todo`
