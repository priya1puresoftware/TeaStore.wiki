## Quick Setup 

OThe TeaStore is a micro-service reference and test application to be used in benchmarks and tests. The TeaStore emulates a basic web store for automatically generated, tea and tea supplies. As it is primarily a test application, it features UI elements for database generation and service resetting in addition to the store itself. Follow the below instructions to deploy the app:

1. **First clone this repository**

   ```bash
   git clone https://github.com/DescartesResearch/TeaStore.git
   cd TeaStore
   ```
2. **Deploying the TeaStore using Docker Compose**

   The advantage of using docker-compose is the easy setup of 
   internal networks. This allows the services to communicate with each other using hostnames defined as the service name in the docker-compose file.

   We provide two sample docker-compose files, located under the `examples/docker/` after cloning the repository:
   1. To deploy the TeaStore with Kieker monitoring enabled use:
   `docker-compose -f ./examples/docker/docker-compose_kieker.yaml up -d`
   2. To deploy the TeaStore without Kieker use:
   `docker-compose -f ./examples/docker/docker-compose_default.yaml up -d`

   Both variants by default expose the TeaStore WebUI on port `8080` allowing access to the WebUI under `localhost:8080/tools.descartes.teastore.webui/`.


