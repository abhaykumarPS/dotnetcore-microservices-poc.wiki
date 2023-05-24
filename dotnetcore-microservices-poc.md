## 1. Quick Setup

ASCLAB .NET Core PoC is a very simplified system for insurance agents to sell various kind of insurance products. Insurance agents will have to log in and system will present them with list of products they can sell. Agents will be able to view products and find a product appropriate for their customers. Then they can create an offer and system will calculate a price based on provided parameters.

#### 1. First clone the repository
```console
# git clone https://github.com/asc-lab/dotnetcore-microservices-poc
# cd dotnetcore-microservices-poc
```
#### 2. Now deploy the services
* Running with Docker

  You must install Docker & Docker Compose before.
  Scripts have been divided into two parts:
    * * [infra.yml](https://github.com/asc-lab/dotnetcore-microservices-poc/blob/master/scripts/infra.yml) runs the necessary infrastructure.
    * * [app.yml](https://github.com/asc-lab/dotnetcore-microservices-poc/blob/master/scripts/app.yml) is used to run the application.
    You can use scripts to build/run/stop/down all containers.
    To run the whole solution:
     ```console
     ./infra-run.sh
     ./app-run.sh
     ```
Once the application and infrastructure are started you can open http://localhost:8080/ in your browser and see our welcome page. Once there you can use Account menu item to log into the system. Valid users and passwords can be found [here] (https://github.com/asc-lab/dotnetcore-microservices-poc/blob/master/AuthService/DataAccess/InsuranceAgentsInMemoryDb.cs). You can for example login as admin with password admin.

* Manual running

  **Prerequisites**

    Install [PostgreSQL](https://www.postgresql.org/)

    Install [RabbitMQ](https://www.rabbitmq.com/).

    Install [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)
