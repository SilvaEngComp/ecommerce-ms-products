# ecommerce-ms-products

## Overview

`ecommerce-ms-products` is the product catalog microservice of the e-commerce platform. It owns the product data: each product has a generated code, a name, and a unit price. The service exposes a REST API to register products, retrieve one by its code, and list the catalog.

The rest of the platform refers to products by code. The Order service calls this service when an order is created, to check that the product of each item exists, and again when it assembles the order details, to load the product names.

## API

The service listens on port `8081`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/products` | Register a product with `name` and `unitPrice` |
| `GET` | `/products/{code}` | Retrieve a product by its code, or `404` when it does not exist |
| `GET` | `/products` | List all products |

The API is documented with springdoc-openapi; Swagger UI is served at `/swagger-ui.html`.

## Architecture

Web and mobile applications browse the catalog through REST, and the Order service queries it by product code. The Product service keeps its data in its own PostgreSQL database, `ecommerceproducts`, and takes no part in the intended Kafka event flow between orders, billing, and logistics.

Inside the service the code follows a ports-and-adapters layout:

- `ProdutoController` is the REST adapter and delegates to `ProductService`.
- `ProductService` implements the input ports `CreateProductUseCase`, `GetProductUseCase`, and `FindAllProductUseCase`.
- `ProductOutputPort` is the persistence contract, implemented by `PostGresProductAdapter`.
- The adapter maps requests, entities, and DTOs with MapStruct (`ProductMapper`) and persists them through Spring Data JPA (`JpaProductRepository`) in the `products` table.

### Platform architecture

The highlighted Products service is shown in the wider platform. Dashed connections show the intended downstream invoicing and shipping workflow, not functionality implemented in the Orders repository.

```mermaid
flowchart TB
    User["User"] --> Web["Web Application"]
    User --> Mobile["Mobile Application"]
    Bank["Bank / Payment Provider"]

    subgraph Platform["Distributed Microservices Platform"]
        subgraph ProductContext["Product Bounded Context - this service"]
            ProductAPI["ecommerce-ms-products<br/>Product Service<br/>Java / Spring Boot"]
            ProductDB[("PostgreSQL<br/>ecommerceproducts")]
            ProductAPI ==> ProductDB
        end
        subgraph CustomerContext["Customer Bounded Context"]
            CustomerAPI["Clients Service"]
            CustomerDB[("PostgreSQL<br/>Customers")]
            CustomerAPI --> CustomerDB
        end
        subgraph OrderContext["Order Bounded Context"]
            OrderAPI["Order Service"]
            OrderDB[("PostgreSQL<br/>Orders")]
            OrderAPI --> OrderDB
        end
        subgraph BillingContext["Billing Bounded Context"]
            BillingAPI["Billing Service"]
            BillingDB[("PostgreSQL<br/>Invoices")]
            BillingAPI --> BillingDB
        end
        subgraph LogisticsContext["Logistics Bounded Context"]
            LogisticsAPI["Logistics Service"]
            LogisticsDB[("PostgreSQL<br/>Shipments")]
            LogisticsAPI --> LogisticsDB
        end
        subgraph Kafka["Apache Kafka"]
            PaidTopic["ecommerce.payed-orders"]
            InvoicedTopic["Invoiced event"]
            ShippedTopic["Shipped event"]
        end
    end

    Web ==>|REST| ProductAPI
    Web -->|REST| CustomerAPI
    Web -->|Create order| OrderAPI
    Mobile ==>|REST| ProductAPI
    Mobile -->|REST| CustomerAPI
    Mobile -->|Create order| OrderAPI
    Bank -->|Payment status callback| OrderAPI
    OrderAPI -->|Validate and retrieve customer| CustomerAPI
    OrderAPI ==>|Validate and retrieve products| ProductAPI
    OrderAPI -->|Publish paid order| PaidTopic
    PaidTopic -.->|Intended| BillingAPI
    BillingAPI -.-> InvoicedTopic
    InvoicedTopic -.-> OrderAPI
    InvoicedTopic -.-> LogisticsAPI
    LogisticsAPI -.-> ShippedTopic
    ShippedTopic -.-> OrderAPI

    classDef service fill:#D6EAF8,stroke:#2471A3,stroke-width:2px,color:#17202A
    classDef database fill:#D5F5E3,stroke:#239B56,stroke-width:2px,color:#17202A
    classDef event fill:#FCF3CF,stroke:#D4AC0D,stroke-width:2px,color:#17202A
    classDef external fill:#FADBD8,stroke:#C0392B,stroke-width:2px,color:#17202A
    classDef highlight fill:#F5B041,stroke:#AF601A,stroke-width:4px,color:#17202A
    class CustomerAPI,OrderAPI,BillingAPI,LogisticsAPI service
    class CustomerDB,OrderDB,BillingDB,LogisticsDB database
    class PaidTopic,InvoicedTopic,ShippedTopic event
    class Bank external
    class ProductAPI,ProductDB highlight
    style ProductContext fill:#FEF5E7,stroke:#AF601A,stroke-width:3px,color:#17202A
```

### Product workflow

```mermaid
flowchart LR
    Application["Client application"] -->|2. Create, get or list products| Products["Products service"]
    Orders["Orders service"] -->|3. Get product by code| Products
    Products -->|2. Save or retrieve products| Database[("PostgreSQL<br/>ecommerceproducts")]
```

## Running locally

The service needs Java 21 and a PostgreSQL database named `ecommerceproducts` on `localhost:5555`; the connection settings are in `src/main/resources/application.yaml`. The Docker Compose file in the `database` folder of [ecommerce-ms-services](https://github.com/SilvaEngComp/ecommerce-ms-services) starts PostgreSQL on that port.

```
./gradlew bootRun
```
