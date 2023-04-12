# Todoo's Wiki Page

To follow the documentation below, the following requirements are needed:

- Docker
- Docker Account (Optional)
- Docker Desktop (Optional)
- AWS CLI
- AWS Account
- NodeJS

## Table of Contents

- [Building the Docker Image](#building-the-docker-image)
- [Running the Docker Image](#running-the-docker-image)
- [Running the Docker Image (Docker Desktop)](#running-the-docker-image-docker-desktop)
- [Creating an ECR Repository](#creating-an-ecr-repository)
- [Pushing the Docker Image to ECR Repository](#pushing-the-docker-image-to-ecr-repository)

## Building the Docker Image

To build the Docker image, run the following command:

```bash
docker build -t todo:latest .
```

The command above builds a Docker image with the tag `todo:latest` using the `Dockerfile` in the current working directory

## Running the Docker Image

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

## Running the Docker Image (Docker Desktop)

1. Select `Images` from the right sidebar
2. Find the name of the image and click on the run button

![image](https://user-images.githubusercontent.com/69208399/231583784-3fd4f11b-cd64-4cca-a6e9-f4bd9b562d96.png)

3. Enter the name of the image into the container name to identify it
4. Enter port `80` into the host port

![image](https://user-images.githubusercontent.com/69208399/231584616-eb4fa559-2819-48e9-8829-fbfc5bb80f84.png)

The reason why port `80` is used is to allow the following links to be used to view the NextJS webapp:

- [http://localhost](http://localhost)
- [http://127.0.0.1](http://127.0.0.1)

Afterwards, just click on `Run` to start the container

To stop the container, navigate to `Containers` and click on the trash bin next to the `todo` named container

![image](https://user-images.githubusercontent.com/69208399/231585956-0eec30fb-a238-4af9-b839-6ce1f985e5d5.png)

## Creating an ECR Repository

1. Login to AWS
2. Navigate to the `Elastic Container Registry` service
3. Make sure you are in `Singapore`/`ap-southeast-1`
4. Click on `Repositories`
5. Under `Private`, click on `Create repository`

![image](https://user-images.githubusercontent.com/69208399/231587156-aec2863c-b999-4cca-b37f-75df68bc6476.png)

6. Fill in a repository name, preferably using the same name as your GitHub repository

![image](https://user-images.githubusercontent.com/69208399/231587849-c1162c82-e9ff-424b-b038-5ae9992a40c6.png)

Afterwards, scroll to the bottom and click `Create repository` to successfully create an ECR repository

## Pushing the Docker Image to ECR Repository

Before pushing the Docker image, we need to retrieve the ECR repository URI to log in to Docker as AWS

1. Copy the URI that has been blocked out for safety reasons within the image below

![aws-ecr](https://user-images.githubusercontent.com/69208399/231589784-756db359-0992-4890-b9fc-5d50ab528a8a.png)

2. Use the following commands in your terminal to login and push the image into ECR

```bash
aws ecr get-login-password --region *region* | docker login -u AWS --password-stdin *aws_account_id.dkr.ecr.region.amazonaws.com*
```

Fill in the appropriate `region` and replace `aws_account_id.dkr.ecr.region.amazonaws.com` with the URI without the repository name behind

Afterwards, push the Docker image into ECR

```bash
docker push todo:latest
```

You can replace whatever image name and tag that you assigned previously with the ones used
