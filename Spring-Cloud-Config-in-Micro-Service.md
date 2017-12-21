# Spring Cloud Config in Micro Service
Spring Cloud Config provides server and client-side support for externalized configuration in a distributed system. With the Config Server you have a central place to manage external properties for applications across all environments.


![Spring cloud config](https://github.com/pham-brian/images/blob/master/scc-standalone-setup.png)
![integrate with eureka](https://github.com/pham-brian/images/blob/master/spring%20cloud%20service%20and%20eureka.png)

* [spring-cloud-server](https://github.com/pham-brian/spring-cloud-server)  works as Spring Cloud Config server
* [configuration-repo](https://github.com/pham-brian/configuration-repo) works as remote git repo to store all configuration
* [other micro-services](https://github.com/pham-brian/spring-cloud-client) works as Spring Cloud Config clients, and we don't need to maintain configuration in micro-service project (*.properties, .yml) anymore.

# Set up spring-cloud-server in your local
update file application.yml with these config:

spring.cloud.config.server.git.uri: point to remote git repo

spring.cloud.config.server.git.username: github account

spring.cloud.config.server.git.password: github password

# How to change configuration without re-start application
Access to remote git repo and change any configuration, using `git push` to push changes to remote repo. Spring Cloud Config server will be updated automatically, but in client we have to call method /refresh(POST method) to get the update.
