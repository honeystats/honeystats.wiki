Each service repo (ssh, web, etc.) will have a `Dockerfile` for building a container to run that service.

Make sure to have an `EXPOSE` directive for the port the container needs to listen on.

These containers should only output JSON documents to standard output, for consumption by elasticsearch.

`honeystats` repo will contain a `docker-compose` setup for running all the services.