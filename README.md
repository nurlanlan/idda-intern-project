# IDDA Internship Microservices Project

A Java internship project organized into independently built services for authentication, user accounts, cards, products, and payments. Spring Cloud Gateway provides a single HTTP entry point. The repository also contains a service registry module.

## Services and communication

| Module | Responsibility | Gateway path | Local port |
| --- | --- | --- | ---: |
| `api-gateway` | Routes HTTP traffic through a JWT filter | Entry point | 8080 |
| `auth-service` | Authentication and token handling | `/api/auth/**` | 8082 |
| `user-service` | User account operations | `/api/users/**` | 8081 |
| `card-service` | Card operations | `/api/cards/**` | 8083 |
| `product-service` | Product operations | `/api/products/**` | 8084 |
| `payment-service` | Payment operations | `/api/payments/**` | 8085 |
| `service-registry` | Service registry module | — | Module configuration |

```mermaid
flowchart TD
  Client --> Gateway[API gateway and JWT filter]
  Gateway --> Auth[Authentication service]
  Gateway --> User[User service]
  Gateway --> Card[Card service]
  Gateway --> Product[Product service]
  Gateway --> Payment[Payment service]
  Auth --> RabbitMQ
  User --> RabbitMQ
  Auth --> Redis
```

The active routes in [GatewayConfig.java](api-gateway/src/main/java/com/idda/project/api_gateway/config/GatewayConfig.java) forward to local HTTP endpoints. The gateway routing table uses fixed upstream ports. Authentication and user service configuration includes RabbitMQ. Authentication also configures Redis. Authentication, user, card, product, and payment services have their own PostgreSQL connection settings.

## Local development

Use a JDK compatible with the module’s Gradle build, and PostgreSQL, RabbitMQ, and Redis instances configured for local development. Docker can run those dependencies locally if you already use it for development. The repository does not include a root Compose workflow.

1. Configure each service using its `src/main/resources/application.properties` or `application.yml`. Create the PostgreSQL databases expected by the individual modules, then set the JDBC URL, username, and password in local overrides.
2. Set RabbitMQ host, port, and credentials for the auth and user services, plus the Redis host and port for auth. Configure matching development signing values for the gateway and auth service. Use local environment variables or an untracked local configuration source for credentials and cryptographic keys.
3. Run the services in individual terminals. Start the supporting infrastructure and domain services before exercising the gateway. For example, from the repository root:

   ```bash
   (cd auth-service && bash ./gradlew bootRun)
   ```

   Start the gateway in another terminal:

   ```bash
   (cd api-gateway && bash ./gradlew bootRun)
   ```

Use the relevant controller mappings for concrete methods and payloads under the route prefixes above. For integration work, begin with a versioned local dependency setup and a smoke test for one authenticated flow across the gateway.
