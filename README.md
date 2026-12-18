```
spring.application.name=API-GATEWAY
server.port=8080

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

spring.cloud.gateway.server.webmvc.routes[0].id=USER-SERVICE
spring.cloud.gateway.server.webmvc.routes[0].uri=lb://USER-SERVICE
spring.cloud.gateway.server.webmvc.routes[0].predicates[0]=Path=/api/users/**

spring.cloud.gateway.server.webmvc.routes[1].id=PROJECT-SERVICE
spring.cloud.gateway.server.webmvc.routes[1].uri=lb://PROJECT-SERVICE
spring.cloud.gateway.server.webmvc.routes[1].predicates[0]=Path=/api/projects/**

spring.cloud.gateway.server.webmvc.routes[2].id=ISSUE-SERVICE
spring.cloud.gateway.server.webmvc.routes[2].uri=lb://ISSUE-SERVICE
spring.cloud.gateway.server.webmvc.routes[2].predicates[0]=Path=/api/issues/**


spring.application.name=ISSUE-SERVICE
server.port=8083

spring.datasource.url=jdbc:mysql://localhost:3306/issue_db
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/


spring.application.name=EUREKA-SERVER
server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false


