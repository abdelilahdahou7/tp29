# TP 29: Event-Driven Architecture with RabbitMQ

## Objective
Implement an event-driven microservices architecture using RabbitMQ. The goal is to decouple services using asynchronous messaging (Exchanges and Queues).

## Implementation Details

### RabbitMQ Configuration
We have configured RabbitMQ with the following components:

1.  **Exchange**: `2iteExchange`
    -   **Type**: Direct
    -   **Durability**: Durable
    -   Used to route messages to specific queues based on routing keys.

    ![RabbitMQ Exchange](rabbitmq-exchange.png)

2.  **Queue**: `2iteQueue`
    -   **Durability**: Durable
    -   Bound to `2iteExchange`.
    -   Used to buffer messages for consumers.

    ![RabbitMQ Queue](rabbitmq-queue.png)

## Verification
-   **Exchange Status**: Confirmed created and active in RabbitMQ Management Console.
-   **Queue Status**: Confirmed bound and ready to accept messages (Ready: 2, Total: 2).
