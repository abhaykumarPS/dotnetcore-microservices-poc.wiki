## 1. Quick Setup

ASCLAB .NET Core PoC is a very simplified system for insurance agents to sell various kinds of insurance products. Insurance agents will have to log in and the system will present them with a list of products they can sell. Agents will be able to view products and find a product appropriate for their customers. Then they can create an offer and the system will calculate a price based on provided parameters.

#### 1. First clone the repository
```console
# git clone https://github.com/asc-lab/dotnetcore-microservices-poc
# cd dotnetcore-microservices-poc
```
#### 2. Now deploy the services
  **2.1 Running with Docker**

  You must install Docker & Docker Compose before.
  Scripts have been divided into two parts:
    *  [infra.yml](https://github.com/asc-lab/dotnetcore-microservices-poc/blob/master/scripts/infra.yml) runs the necessary infrastructure.
    *  [app.yml](https://github.com/asc-lab/dotnetcore-microservices-poc/blob/master/scripts/app.yml) is used to run the application.
    You can use scripts to build/run/stop/down all containers.
    To run the whole solution:
     ```console
     ./infra-run.sh
     ./app-run.sh
     ```
Starting services locally with docker-compose
To deploy the services locally with docker-compose and Java first, we need to run the script files to compile the package. Run the command mentioned below to install the dependencies and deploy the services.

   *  Now check all the images are built by using the below-mentioned command:-
   
  ```console
     # cd script/
     # ./infra-run.sh
     # ./app-run.sh
     # docker images
      REPOSITORY                                                  TAG                                        IMAGE ID       CREATED         SIZE
      dotnet-product-service                                      latest                                     5c11720e4aba   23 hours ago    238MB
      dotnet-pricing-service                                      latest                                     8fa113e0b577   23 hours ago    258MB
      dotnet-agent-portal-gateway                                 latest                                     7440a6862ef5   23 hours ago    222MB
      dotnet-policy-service                                       latest                                     77b0c6080535   23 hours ago    229MB
      dotnet-dashboard-service                                    latest                                     d51dbf5b6a80   23 hours ago    225MB
      dotnet-policy-search-service                                latest                                     b9951fcd6f93   23 hours ago    225MB
      dotnet-chat-service                                         latest                                     5c7bd688acdc   23 hours ago    220MB
      dotnet-payment-service                                      latest                                     8999989f9d5c   23 hours ago    271MB
      eureka-server                                               latest                                     10dd2d20c5d3   23 hours ago    233MB
      dotnet-auth-service                                         latest                                     fbc85c7f5bee   23 hours ago    219MB
      dotnet-web-vue                                              latest                                     3b689c95574c   23 hours ago    188MB
  ```
 
 * Now check all the containers are running by using the below-mentioned command:-
    
    ```console
    CONTAINER ID   IMAGE                           COMMAND                STATUS        PORTS                                 NAMES                                                                                                                                      
    bb994bc416ff   dotnet-policy-search-service   "dotnet PolicySearch…"    Up    0.0.0.0:5060->5060/tcp, :::5060->5060/tcp dotnet-policy-search-service                                                                                                      
    0f2daee2c213   dotnet-dashboard-service       "dotnet DashboardSer…"    Up    0.0.0.0:5035->5035/tcp, :::5035->5035/tcp dotnet-dashboard-service                                                                                               
    44f416f0adb9   dotnet-agent-portal-gateway    "dotnet AgentPortalA…"    Up    0.0.0.0:8099->8099/tcp, :::8099->8099/tcp  dotnet-agent-portal-gateway                                                                                                           
    89827e66b2ab   dotnet-product-service         "dotnet ProductServi…"    Up    0.0.0.0:5030->5030/tcp, :::5030->5030/tcp  dotnet-product-service                                                                                                         
    1280101d53f8   dotnet-web-vue                 "/docker-entrypoint.…"    Up    0.0.0.0:8080->80/tcp, :::8080->80/tcp      dotnet-web-vue                                                                                                           
    4f51d0beccef   dotnet-payment-service         "dotnet PaymentServi…"    Up    0.0.0.0:5070->5070/tcp, :::5070->5070/tcp  dotnet-payment-service                                                                                                             
    e538aee8b376   dotnet-policy-service          "dotnet PolicyServic…"    Up    0.0.0.0:5050->5050/tcp, :::5050->5050/tcp  dotnet-policy-service                                                                                                         
    a6737232de92   dotnet-chat-service            "dotnet ChatService.…"    Up    0.0.0.0:4099->4099/tcp, :::4099->4099/tcp  dotnet-chat-service                                                                                                        
    f8bbf3a3ded0   dotnet-auth-service            "dotnet AuthService.…"    Up    0.0.0.0:6060->6060/tcp, :::6060->6060/tcp  dotnet-auth-service                                                                                                        
    e8bf95cc014b   dotnet-pricing-service         "dotnet PricingServi…"    Up    0.0.0.0:5040->5040/tcp, :::5040->5040/tcp  dotnet-pricing-service                                                                                                         
    8132cfc6b929   rabbitmq:3-management          "docker-entrypoint.s…"    Up    4369/tcp, 5671/tcp, 0.0.0.0:5672->5672/tcp, :::5672->5672/tcp, 
                     15671/tcp, 15691-15692/tcp, 25672/tcp, 0.0.0.0:15672->15672/tcp, :::15672->15672/tcp   rabbit
    d5aa82b1d207   eureka-server                  "java -jar /app/eure…"    Up    0.0.0.0:8761->8761/tcp, :::8761->8761/tcp   eureka-server                                                                                                          
    3b1d1ccdaaae    postgres                       "docker-entrypoint.s…"    Up    0.0.0.0:5432->5432/tcp, :::5432->5432/tcp    postgres                                                                                                          
    ```

   *  Once the application and infrastructure are started you can open http://localhost:8080/ in your browser and see our welcome page. Once there you 
      can use the Account menu item to log into the system. Valid users and passwords can be found [here] (https://github.com/asc-lab/dotnetcore-croservices- 
      poc/blob/master/AuthService/DataAccess/InsuranceAgentsInMemoryDb.cs). You can for example login as admin with password admin.
 
![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/b91f7684-44a1-4b42-a634-732188c67c8a)

  **2.2 Manual running**

For the deployment of microservices, you need to install the below packages and dependencies on your machine. Install [PostgreSQL](https://www.postgresql.org/), Install [RabbitMQ](https://www.rabbitmq.com/). Install [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)
   
  * Init databases

  For Windows, you can follow the below steps:

   ```bash
   cd postgres
   "PATH_TO_PSQL.EXE" --host "localhost" --port EXAMPLE_PORT --username "EXAMPLE_USER" --file "createdatabases.sql"
   ```
  For Linux, you can follow the below steps:

   ```bash
   sudo -i -u postgres
   psql --host "localhost" --port 5432 --username "postgres" --file "PATH_TO_FILE/createdatabases.sql"
   ```
   This script should create `lab_user` user and the following databases: `lab_netmicro_payments`, `lab_netmicro_jobs`, `lab_netmicro_policy` and 
   `lab_netmicro_pricing`.

* Run Eureka:
    
   The service registry and discovery tool for our project is Eureka. It is included in the project.
   In order to start it open the terminal/command prompt.

```bash
cd eureka-server
./gradlew.[bat] bootRun
```
   
This should start with Eureka and you should be able to go to http://localhost:8761/ and see Eureka's management panel.

   * Build

     *  Build all projects from the command line without testing:

For Windows:-
   ```bash
   cd scripts
   build-without-tests.bat
   ```
  
For Linux:-

```bash
cd scripts
./build-without-tests.sh
```
  
  * * Build all projects from the command line without test:
 
For Windows:-

 ```bash
 cd scripts
 build.bat
 ```

For Linux:-

```bash
cd scripts
./build.sh
```

* Run specific service

   Go to a folder with a specific service (`PolicyService`, `ProductService` etc) and use the `dotnet run` command.

## 2. Features   


**2.1. Web** - A VueJS Single Page Application that provides insurance agents the ability to select the appropriate products for their customers, calculate price, create an offer, and conclude the sales process by converting the offer to policy. This application also provides search and view functions for policies and offers. Frontend talks to backend services via `agent-portal-gateway`.

**2.2. Agent Portal API Gateway** - An Agent Portal API Gateway is a component in a software architecture that acts as an entry point for agent-related services and APIs in an agent portal system. In the case in the future, we add a Xamarin mobile app to our system, we will need to build a dedicated API gateway for it. API gateway provides also a security barrier and does not allow unauthenticated requests to be passed to backend services. Another popular usage of API gateways is a content aggregation from multiple services.

**2.3. Auth Service** - In a microservices-based system, an Authentication Service is responsible for handling user authentication and authorization. It provides a centralized mechanism for managing user identities, validating credentials, generating access tokens, and enforcing security policies.

![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/143238f1-9710-4e14-8c3a-34ee0989e1ff)

**2.4. Chat Service** - Chat Service typically handles the communication and messaging functionality between users or participants in a system. It allows users to send messages, engage in real-time chat, and potentially supports features like group chats, notifications, and presence awareness.

![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/8b243769-6903-4b5b-a9e3-2428e70da7ae)

**2.5. Payment Service** - main responsibilities: create Policy Account, show Policy Account list, register in payments from bank statement file. \
This module is taking care of managing policy accounts. Once the policy is created, an account is created in this service with expected money income.  PaymentService also implementation of a scheduled process whereas a CSV file with payments is imported and payments are assigned to policy accounts. This component shows asynchronous communication between services using RabbitMQ and the ability to create background jobs. It also features accessing the database using Dapper.

**2.6. Policy Service** - Creates offers, and converts offers to insurance policies. \
In this service, we demonstrated the usage of the CQRS pattern for better read/write operation isolation. This service demonstrates two ways of communication between services: synchronous REST-based calls to `PricingService` through HTTP Client to get the price, and asynchronous event-based using RabbitMQ to publish information about newly created policies. In this service, we also access RDBMS using NHibernate.

![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/55f70003-5ceb-45a3-95d3-927dd5a1449a)

**2.7. Policy Search Service** - provides insurance policy search. \
This module listens for events from RabbitMQ, converts received DTOs to “read model” and indexes given model in ElasticSearch to provide advanced search capabilities.
![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/12029dea-cb43-4fe6-a6ed-5a5ae0507744)

**2.8. Pricing Service** - A service responsible for the calculation of price for a given insurance product based on its parametrization. \
For each product, a tariff should be defined. The tariff is a set of rules on the basis of which the price is calculated. DynamicExpresso was used to parse the rules. During the policy purchase process, the `PolicyService` connects with this service to calculate a price. Price is calculated based on the user’s answers to defined questions.
![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/0130cf2f-f9ba-468f-8bd7-e38628499a01)


**2.9. Product Service** - Simple insurance product catalog. \
It provides basic information about each insurance product and its parameters that can be customized while creating an offer for a customer.

![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/e88ac6ec-8de0-4c51-8dd4-8a792c15db74)

**2.10. Document Service** - This service uses JS Report to generate pdf certificates.

**2.11. Dashboard Service** - Dashboard that presents sales statistics. \
Business dashboards that present our agent's sales results. Dashboard service subscribes to events of selling policies and indexes sales data in ElasticSearch. Then ElasticSearch aggregation framework is used to calculate sales stats like total sales and a number of policies per product per time period, sales per agent in a given time period, and sales timeline. Sales stats are nicely visualized using ChartJS.

![image](https://github.com/abhaykumarPS/dotnetcore-microservices-poc/assets/92078754/3fb69055-5f69-4156-a6fd-964b87fa9322)


 Each business microservice has also **.Api project** (`PaymentService.Api`, `PolicyService.Api`, etc.), where we defined commands, events, queries and 
 operations and **.Test project** (`PaymentService.Test`, `PolicyService.Test`) with unit and integration tests.



