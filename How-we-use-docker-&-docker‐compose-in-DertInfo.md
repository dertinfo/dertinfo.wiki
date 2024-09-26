# Using docker & docker-compose in DertInfo

In DertInfo we use docker to create images for each of the workloads in the estate and then docker-compose to arcetrate them. We do this as it's likely a lot of knowledge that would be required and lots of issues that are likely to be met in setting up all of the individual parts locally and expect them to work. 

If you've ever gone to day one on a new job and done some productive work and committed some code on day one then you're one of the few and this is why we've adopted docker and docker-compose here.

If you've never used docker before it shouldn't be a problem most of the work is already done such as writing the Dockerfiles to build the images. We've constructed the docker-compose files so that you can simply run these and the dependencies should start in the right order.  

In short we're trying to give you the ability to work on the bits that you're familiar with without having to deal with the rest. The alternative is to run all services locally which would be a big barrier to entry for contribution. 

# GitHub Codespaces

In the event that you do not use docker which many wont and can be a little tricky to setup locally (especially on windows) then we've provided an option to skip that and run docker inside a codespace. (if you are doing further reading this is docker-in-docker)

# Docker In The Workloads

## Dockerfile

Each workload has a Dockerfile. This allows us to build the docker image using Azure DevOps Pipelines when there is a commit to the "main" branch of the source code repository. That pipeline builds the docker image and uploads it to docker hub. This then mean that the image at docker hub is always inline with the main branch of the commited code.

## Docker Compose

Located in the infra/docker folder there is a file of "docker-compose.yml". This file informs the docker service what images we want to run as containerised instances of our application. 

For example if you are running the web front end we might want to run the API, image storage, the database and the image resize functionality in containers to allow us to work on the front end effectively. 

## Commands

It is intended that if you are working on any one of the repositories you can open the codespace or clone the repo and then get started with your development by issuing the following commands from the root of the repository

```
cd infra/docker
docker-compose up
```

This will run all workloads that your project depends upon and the workload itself build from it's Dockerfile. Please note that this is not the best way to work on the solution as the developer feedback loop will be terrible but this setup allows for you to validate that your environment should work with all the latest code before you start any development as this simulates the full environment using the latest "main" branch code of all dependencies via the latest image at docker Hub for the dependencies and the code that you've just cloned or pulled. 

When you need to do actual development work see the sections in the relevant README.md for the project as to how to run the individual workload locally. This will give you the shorted feedback look or hot reload capability depending on the workload that you're working with. 

If you have any questions or would like more information in this documentation please raise an issue and we'll look to provide more information [raise a documentation issue](https://github.com/dertinfo/dertinfo/issues/new?assignees=&labels=documentation&projects=&template=documentation-update.md&title=%5BDocs%5D)








