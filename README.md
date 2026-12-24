```

package com.deloitte;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("*")
                .allowedHeaders("*");
    }
}





spring.application.name=APIGateway
server.port=8080

# Eureka Client
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

# ==============================
# API GATEWAY ROUTES
# ==============================

# Issue Service
spring.cloud.gateway.server.webmvc.routes[0].id=IssueService
spring.cloud.gateway.server.webmvc.routes[0].uri=lb://IssueService
spring.cloud.gateway.server.webmvc.routes[0].predicates[0]=Path=/api/issues/**

# Project Service
spring.cloud.gateway.server.webmvc.routes[1].id=ProjectService
spring.cloud.gateway.server.webmvc.routes[1].uri=lb://ProjectService
spring.cloud.gateway.server.webmvc.routes[1].predicates[0]=Path=/api/projects/**

# User Service
spring.cloud.gateway.server.webmvc.routes[2].id=UserService
spring.cloud.gateway.server.webmvc.routes[2].uri=lb://UserService
spring.cloud.gateway.server.webmvc.routes[2].predicates[0]=Path=/api/users/**

# ==============================
# SWAGGER CONFIGURATION
# ==============================

springdoc.swagger-ui.enabled=true
springdoc.swagger-ui.path=/swagger-ui.html

springdoc.swagger-ui.urls[0].name=Issue Service
springdoc.swagger-ui.urls[0].url=/v3/api-docs/issues

springdoc.swagger-ui.urls[1].name=Project Service
springdoc.swagger-ui.urls[1].url=/v3/api-docs/projects

springdoc.swagger-ui.urls[2].name=User Service
springdoc.swagger-ui.urls[2].url=/v3/api-docs/users

# ==============================
# SWAGGER API DOCS ROUTES
# ==============================

# Issue Service OpenAPI
spring.cloud.gateway.server.webmvc.routes[3].id=Issue-OpenAPI
spring.cloud.gateway.server.webmvc.routes[3].uri=lb://IssueService
spring.cloud.gateway.server.webmvc.routes[3].predicates[0]=Path=/v3/api-docs/issues
spring.cloud.gateway.server.webmvc.routes[3].filters[0]=SetPath=/v3/api-docs

# Project Service OpenAPI
spring.cloud.gateway.server.webmvc.routes[4].id=Project-OpenAPI
spring.cloud.gateway.server.webmvc.routes[4].uri=lb://ProjectService
spring.cloud.gateway.server.webmvc.routes[4].predicates[0]=Path=/v3/api-docs/projects
spring.cloud.gateway.server.webmvc.routes[4].filters[0]=SetPath=/v3/api-docs

# User Service OpenAPI
spring.cloud.gateway.server.webmvc.routes[5].id=User-OpenAPI
spring.cloud.gateway.server.webmvc.routes[5].uri=lb://UserService
spring.cloud.gateway.server.webmvc.routes[5].predicates[0]=Path=/v3/api-docs/users
spring.cloud.gateway.server.webmvc.routes[5].filters[0]=SetPath=/v3/api-docs





