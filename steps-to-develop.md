Here is the step by step procedure to develop the project and required tools, in details 
 
# 🌱 1. Project Setup

a.  Install tools:

* [Java JDK 17+]

* Eclipse IDE or IntelliJ

* [MySQL Community Server]

b. Generate Spring Boot project:

* Go to https://start.spring.io/

* Choose:

        * Project: Maven

        * Language: Java

        * Spring Boot Version: 3.2.x (or latest stable)

        * Project Name: PizzaExpress

        * Group: com.example

        * Artifact: pizza

        * Dependencies:

           * Spring Web

           * Spring Data JPA

           * MySQL Driver

           * Thymeleaf

* Click Generate to download the project ZIP.

# 2. Import Project into IDE

* Open Eclipse → File → Import → Existing Maven Projects → Select the extracted project.

* Clean and build the project.

#  3. Setup Database

* Create a database in MySQL

# 4. Create Project Structure

> Under src/main/java/com/example/pizza, create packages:

   * controller

   * entity

   * repository

   * enums

> Under src/main/resources/templates: add HTML pages.

> Under static/css: add CSS files.


# 5. Build Core Features

* Define Entity classes (Customer, OrderItem)

* Define Enum for OrderStatus

* Create Repositories (CustomerRepository, OrderItemRepository)

* Create OrderController:

          * Show form

          * Submit order

          * List orders

          * Show success page

          * Check order status

# 6. Add Frontend Pages

> Create form.html, orderList.html, success.html, orderStatus.html

> Style with CSS in static/css/styles.css

# 7. Run and Test the Project

*  Run using SpringBootApplication class.

*  Open browser: http://localhost:8080

*  Test order placing, view orders, order status

                                   

  to getCode: [click](https://github.com/rakeshsajjarao07/PizzaExpress.git) here





