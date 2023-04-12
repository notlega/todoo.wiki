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
- [Creating an ECS Cluster](#creating-an-ecs-cluster)
- [Creating a Task Definition](#creating-a-task-definition)
- [Starting an ECS Service](#starting-an-ecs-service)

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

## Creating an ECS Cluster

Use the old ECS Experience for this part

To deactivate the new ECS Experience, click the switch on the top left after navigating to `Elastic Container Service`

1. Navigate to `Elastic Container Service`
2. Click on `Clusters` on the left sidebar
3. Click on `Create Cluster` to start the creation process

![image](https://user-images.githubusercontent.com/69208399/231595383-7dd299af-c88f-490f-a432-55c4c2c2564e.png)

4. Select `EC2 Linux + Networking` and click `Next step` to continue

![image](https://user-images.githubusercontent.com/69208399/231596292-680d2eb0-c8c8-4448-98c3-d5db44ee3e07.png)

5. Name your cluster
6. Choose your instance type, for this example a `t3.micro` will be used

![image](https://user-images.githubusercontent.com/69208399/231601310-436c9138-21e5-463b-ae82-418b23e2f4c3.png)

7. Click on `Create cluster` to create a new cluster

## Creating a new Task Definition

1. Select `Task Definitions` from the left sidebar
2. Click on `Create new Task Definition` to begin the process

![image](https://user-images.githubusercontent.com/69208399/231601777-d0699c44-c76b-4d2d-ae88-c399ec7818fc.png)

3. Click on `EC2` and `Next step` to continue

![image](https://user-images.githubusercontent.com/69208399/231602307-4c3848de-7fab-47fc-ae60-4516d89f5f04.png)

4. Enter a task definition name, preferably the repository name
5. Set `Task role` to `None`

![image](https://user-images.githubusercontent.com/69208399/231602508-b2ec4e6b-2976-4536-99bc-70a915d0a9ce.png)

6. Set `Task memory (MiB)` to 450
7. Set `Task CPU (unit)` 1024
8. Click on `Add container` to define and add a new container to the task

![image](https://user-images.githubusercontent.com/69208399/231602741-7cbbccd0-a5d1-4809-8364-467faf82333b.png)

9. Set `Container name` to the name of the repository
10. Set `Image` as the ECS repository URI, followed by a latest version tag eg. `:latest`
11. Set `Memory Limits (MiB)` to 128 for both `Hard` and `Soft` limits
12. Set `Host port` to 80, `Container port` to 3000
13. Click on `Add` to continue

![image](https://user-images.githubusercontent.com/69208399/231603607-472c05e1-bd90-4849-81eb-66c0f97c18cd.png)

Scroll down and click on `Create` to create a new Task Definition

## Starting an ECS Service

Use the new ECS Experience for this part

To activate the new ECS Experience, click the switch on the top left after navigating to `Elastic Container Service`

1. Select `Clusters` from the left sidebar
2. Click on your cluster, mine was `todo`

![aws-ecs](https://user-images.githubusercontent.com/69208399/231605485-6cde4e85-5099-4ea7-8bfe-7d40d24332ef.png)

3. Click on `Tasks`
4. Click on `Run new task` to start a new task

![image](https://user-images.githubusercontent.com/69208399/231605900-c26c78af-52a8-4c65-b27f-e0706ba79543.png)

5. Set `Launch type` as EC2
6. Set `Application type` as `Service`
7. Set `Family` to todo and leave the revision as the latest unless you need a specific version
8. Set `Service name` as `{repositoryname}-service`
9. Set `Service type` as `Replica`

![image](https://user-images.githubusercontent.com/69208399/231606652-5805c0ae-1498-42bf-a34d-a736d5556049.png)

10. Set `Min running tasks %` to 0

![image](https://user-images.githubusercontent.com/69208399/231607192-798fe214-da7b-42c3-9032-9dd74069cce1.png)

Scroll below and click on `Create` to start the service
