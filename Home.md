# Todoo's Wiki Page

## Table of Contents

- [Building the Docker image](#building-the-docker-image)
- [Running the Docker image](#running-the-docker-image)
- [Running the Docker image (Docker Desktop)](#running-the-docker-image-docker-desktop)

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

## Running the Docker image (Docker Desktop)

1. Select `Images` from the right sidebar
2. Find the name of the image and click on the run button

![image](https://user-images.githubusercontent.com/69208399/231583784-3fd4f11b-cd64-4cca-a6e9-f4bd9b562d96.png)

3. Enter the name of the image into the container name to identify it
4. Enter port `80` into the host port

![image](https://user-images.githubusercontent.com/69208399/231584616-eb4fa559-2819-48e9-8829-fbfc5bb80f84.png)

The reason why port `80` is used is to allow the following links to be used to view the NextJS webapp:

- [http://localhost](http://localhost)
- [http://127.0.0.1](http://127.0.0.1)
