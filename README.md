Until now I learned about config a rabbitmq, create producer

- Some concepts:
  -- producer
  -- consumer
  -- exchane
  -- binding
  -- queue
  --
  Usecase:
- Call with message in string or json that lead to call the Appropriate queue

![alt text](image.png)

- Convert JSON <-> java object

```text
                Java Application
                       │
                       │
                 RabbitTemplate
                       │
                       ▼
            Jackson2JsonMessageConverter
                       │
                Java Object → JSON
                       │
                       ▼
                    RabbitMQ
                       │
                       ▼
                 Consumer Worker
                       │
                JSON → Java Object
```
