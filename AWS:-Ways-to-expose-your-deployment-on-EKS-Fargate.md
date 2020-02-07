## Prerequisite(Not Covered Today):

1. Unless you want to pull and build default image from Dockerhub, you need too write Dockerfile and build.
2. With the image built above, you need to tag it again and push it into ECR
3. Ingress Controller must be set

## Let's check get information about the image you wanna use:

You need to get authorization to ECR first.

* This one itself is very trick when you are new to the system.

* You need get password to ECR with your aws configuration and then pass it to ecr login command

* The simplest way:

`aws ecr get-login-password | docker login --username AWS --password-stdin 414807103329.dkr.ecr.us-east-1.amazonaws.com`

Now we need to get repositories we have.

`aws ecr describe-repositories`

Finally we can get image information.

`aws ecr list-images`

## Deployment, Service and Ingress

* Deploy: create pod with container(s) based on and image

* Service: create service with pod(s)

* Ingress: expose service outside cluster
