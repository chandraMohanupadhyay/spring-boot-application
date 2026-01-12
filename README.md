# Docker pratical workflow and the collaboration strategies Assignment:

# Assignment:1 Optimizing Docker images for production.

Steps: 
1. Use the java-spring boot application
2. Write docker file 
3. With help of jenkins create the docker image with tag "springboot:9"
4. Then push into the  my docker hub repositoty with name "chandramohanupadhyay/springboot"

# Simple Spring Boot with Docker Application#


Build the image using the following command

```bash
$ docker build -t spring-boot-rest-api .
```
Run the Docker container using the command shown below.

```bash
$ docker run -d -p 8080:8080 spring-boot-rest-api
```

The application will be accessible at http://localhost:8080/

# steps