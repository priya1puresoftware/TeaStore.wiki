## 1. Quick Setup 

The TeaStore is a micro-service reference and test application to be used in benchmarks and tests. The TeaStore emulates a basic web store for automatically generated, tea and tea supplies. As it is primarily a test application, it features UI elements for database generation and service resetting in addition to the store itself. Follow the below instructions to deploy the app:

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

   ```
   ubuntu@ip-172-31-30-170:~/TeaStore$ docker-compose -f ./examples/docker/docker-compose_kieker.yaml up -d
   Creating docker_db_1          ... done
   Creating docker_webui_1       ... done
   Creating docker_image_1       ... done
   Creating docker_recommender_1 ... done
   Creating docker_persistence_1 ... done
   Creating docker_auth_1        ... done
   Creating docker_registry_1    ... done

   ```
   2. To deploy the TeaStore without Kieker use:
   `docker-compose -f ./examples/docker/docker-compose_default.yaml up -d`

   ```
   ubuntu@ip-172-31-30-170:~/TeaStore$ docker-compose -f ./examples/docker/docker-compose_default.yaml up -d
   Creating network "docker_default" with the default driver
   Creating docker_webui_1       ... done
   Creating docker_image_1       ... done
   Creating docker_auth_1        ... done
   Creating docker_persistence_1 ... done
   Creating docker_registry_1    ... done
   Creating docker_recommender_1 ... done
   Creating docker_db_1          ... done
   ```

   Both variants by default expose the TeaStore WebUI on port `8080` allowing access to the WebUI under `<Instance_IP>:8080/tools.descartes.teastore.webui/`.

![MicrosoftTeams-image](https://github.com/ossdev07/ARMFAAS/assets/40816837/699920b0-4667-4754-8555-0a363785e301)


## 2. Features 

The TeaStore is a distributed micro-service application featuring five distinct services plus a registry. Each service may be replicated without limit and deployed on separate devices as desired. Services communicate using REST and using the Netflix [Ribbon](https://github.com/Netflix/ribbon) client side load balancer. Each service also comes in a pre-instrumented variant that uses [Kieker](http://kieker-monitoring.net/) to provide detailed information about the TeaStore's actions and behavior.

The five services are as follows:

1. tools.descartes.teastore.webui: WebUI Service
2. tools.descartes.teastore.auth: Authentication Service
3. tools.descartes.teastore.recommender: Recommender Service
4. tools.descartes.teastore.persistence: Persistence Provider Service
5. tools.descartes.teastore.image: Image Provider Service

### 2.1 WebUI

This service provides the user interface, compiling and serving Java Server Pages (JSPs). All data, available categories, their products, product recommendations and images, are retrieved from the Image provider and Persistence service instances. The WebUI service performs preliminary validity checking on user inputs before passing the inputs to the Persistence service. The WebUI focuses purely on presentation and web front-end operations. However, the performance of the WebUI depends on the page that has to be rendered as each page contains at least one picture in different formats.

![MicrosoftTeams-image](https://github.com/ossdev07/ARMFAAS/assets/40816837/699920b0-4667-4754-8555-0a363785e301)

### 2.2 Authentication

This service is responsible for the verification of both the login and the session data of a user. The session data is validated using SHA-512 hashes. For login verification, the BCrypt algorithm is used. The session data includes information about the current shopping cart content, the user’s login status and old orders. Thus, the performance of the hashing for the session data depends on number of articles in the cart and number of old orders. Furthermore, as all session data is passed to the client, the Authentication itself manages to remain stateless and does not need additional information on startup.

![auth](https://github.com/ossdev07/ARMFAAS/assets/40816837/2d14c93c-cf6d-428a-8d30-5fcccae47af3)

### 2.3 Recommender

The Recommender service uses a rating algorithm to recommend products for the user to purchase. The recommendations are based on items other customers bought, on the products in a user’s current shopping cart, and on the product the user is viewing at the time. The initial Recommender instance usually uses the automatically generated data-set, as provided by the persistence service at initial startup, for training. Any additional Recommender instance queries existing Recommender service instances for their training data-set and uses only those purchases for training. This way, all Recommenders stay coherent, recommending identical products for the same input. In addition, using identical training input also ensures that different instances of the Recommender service exhibit the same performance characteristics, which is important for many benchmarking and modeling contexts. The Recommender service queries the Persistence service only once on startup.

![rec](https://github.com/ossdev07/ARMFAAS/assets/40816837/92f1ed05-87db-49da-9919-b4d51aa3d353)

### 2.4 Persistence

The Persistence service provides access and caching for the store’s relational database. Products, their categories, purchases, and registered store users are stored in a relational SQL database. The Persistence service uses caching to decrease response times and to reduce the load on the database itself for improved scalability. The cache is kept coherent across multiple Persistence service instances. We use the EclipseLink JPA implementation as a black-box cache. All data inside the database itself is generated at the first start of the initial persistence instance. By using a persistence service in separation from the actual database, we improve scalability by providing a replicable caching service. However, the performance of the database accesses depends on the content in the database that is changed or can be repopulated during the operation of the store. 


### 2.5 Image Provider

The Image provider serves images of different image sizes to the WebUI when being queried. It optimizes image sizes depending on the target size in the presentation view. The Image provider uses an internal cache and returns the image with the target size from the cache if available. If the image is not available for this size, the image provider uses the largest available image for the category or product, scales it to the target size, and enters it into the cache. It uses a least frequently used cache, reducing resource demand on frequently accessed data. Through the caching, the response time for an image depends on whether this image is in the cache or not. This service queries the Persistence service once on start-up to generate all product images with a fixed random seed.

### 2.6 Registry

The registry is not part of the TeaStore application under test but is a necessary support service. It keeps track of all running service instances, their IP addresses or host names and port numbers under which the services are available. All service instances send keep-alive messages to the registry after registration. If a service unregisters or no keep-alive message is received within a fixed time frame, the service is removed from the list of available service instances. All services can query the list of service instances for a specified service type in order to distribute their outgoing requests between running target instances.

## 3. Performance Testing using Locust.io

[Locust](https://github.com/locustio/locust) is an easy to use, scriptable and scalable performance testing tool written in Python.

To use it with the Teastore, it has to be installed via Python pip. Please use the commands listed below to install the dependencies. 

```
sudo sudo apt-get install python3-pip
pip3 install locust
```

Go to the directory `example/locust` and start the GUI by executing the command `locust` in the shell. After that the GUI is available under http://<Instance_IP>:8089.
There you need to configure the host url of the Teastore webui `<Instance_IP>:8080/tools.descartes.teastore.webui`, the number of simulated users and their spawn rate.

Further instructions and information on e.g. customization and scripting are available in the [documentation](https://docs.locust.io/en/stable/index.html).

Please use the script below to measure application performance. 

```
import logging
from random import randint, choice

from locust import HttpUser, task

# logging
logging.getLogger().setLevel(logging.INFO)


class UserBehavior(HttpUser):

    @task
    def load(self) -> None:
        """
        Simulates user behaviour.
        :return: None
        """
        logging.info("Starting user.")
        self.visit_home()
        self.login()
        self.browse()
        # 50/50 chance to buy
        choice_buy = choice([True, False])
        if choice_buy:
            self.buy()
        self.visit_profile()
        self.logout()
        logging.info("Completed user.")

    def visit_home(self) -> None:
        """
        Visits the landing page.
        :return: None
        """
        # load landing page
        res = self.client.get('/')
        if res.ok:
            logging.info("Loaded landing page.")
        else:
            logging.error(f"Could not load landing page: {res.status_code}")

    def login(self) -> None:
        """
        User login with random userid between 1 and 90.
        :return: categories
        """
        # load login page
        res = self.client.get('/login')
        if res.ok:
            logging.info("Loaded login page.")
        else:
            logging.error(f"Could not load login page: {res.status_code}")
        # login random user
        user = randint(1, 99)
        login_request = self.client.post("/loginAction", params={"username": user, "password": "password"})
        if login_request.ok:
            logging.info(f"Login with username: {user}")
        else:
            logging.error(
                f"Could not login with username: {user} - status: {login_request.status_code}")

    def browse(self) -> None:
        """
        Simulates random browsing behaviour.
        :return: None
        """
        # execute browsing action randomly up to 5 times
        for i in range(1, randint(2, 5)):
            # browses random category and page
            category_id = randint(2, 6)
            page = randint(1, 5)
            category_request = self.client.get("/category", params={"page": page, "category": category_id})
            if category_request.ok:
                logging.info(f"Visited category {category_id} on page 1")
                # browses random product
                product_id = randint(7, 506)
                product_request = self.client.get("/product", params={"id": product_id})
                if product_request.ok:
                    logging.info(f"Visited product with id {product_id}.")
                    cart_request = self.client.post("/cartAction", params={"addToCart": "", "productid": product_id})
                    if cart_request.ok:
                        logging.info(f"Added product {product_id} to cart.")
                    else:
                        logging.error(
                            f"Could not put product {product_id} in cart - status {cart_request.status_code}")
                else:
                    logging.error(
                        f"Could not visit product {product_id} - status {product_request.status_code}")
            else:
                logging.error(
                    f"Could not visit category {category_id} on page 1 - status {category_request.status_code}")

    def buy(self) -> None:
        """
        Simulates to buy products in the cart with sample user data.
        :return: None
        """
        # sample user data
        user_data = {
            "firstname": "User",
            "lastname": "User",
            "adress1": "Road",
            "adress2": "City",
            "cardtype": "volvo",
            "cardnumber": "314159265359",
            "expirydate": "12/2050",
            "confirm": "Confirm"
        }
        buy_request = self.client.post("/cartAction", params=user_data)
        if buy_request.ok:
            logging.info(f"Bought products.")
        else:
            logging.error("Could not buy products.")

    def visit_profile(self) -> None:
        """
        Visits user profile.
        :return: None
        """
        profile_request = self.client.get("/profile")
        if profile_request.ok:
            logging.info("Visited profile page.")
        else:
            logging.error("Could not visit profile page.")

    def logout(self) -> None:
        """
        User logout.
        :return: None
        """
        logout_request = self.client.post("/loginAction", params={"logout": ""})
        if logout_request.ok:
            logging.info("Successful logout.")
        else:
            logging.error(f"Could not log out - status: {logout_request.status_code}")
```

To start load testing using Locust, we need to open multiple ssh windows where Locust instances can be opened. We need one Locust instance window as a master node and 5 Locust instance windows as workers to generate the load perfectly for this setup. Run the [locustfile.py](https://github.com/DescartesResearch/TeaStore/blob/master/examples/locust/locustfile.py) script for 10 minutes to know the value of RPS (Request Per Second), which TeaStore can handle. A Master node needs Worker nodes that connect to it before it can run load tests. Use the below mentioned command on the master locust window:
```
locust -f locustfile.py --master
```
`--master` Set Locust to run in distributed mode with this process as master.

After running the above command, the master node is ready to communicate with the worker node. Now we need to attach the worker nodes to the master node. Use the below mentioned command on each worker node:
```
locust -f locustfile.py --worker --master-host=localhost
```
`--master-host=localhost` Host or IP address of locust master for distributed load testing. Only used when running with `--worker`. Defaults to 127.0.0.1.

**Note:** - In the above command, we used the `--master-host=localhost` flag because we are running the master and worker nodes on the same Locust instance. If you want to run the Locust master and worker node on a different machine, then you need to specify the Locust master node IP in that case `--master-host=<IP of master locust master node>`.

The service will open at port 8089. To view the locust web interface open `http://<Instance IP>:8089` in your local browser.

## Single Node performance test

