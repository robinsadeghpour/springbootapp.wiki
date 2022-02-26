## Prerequisites
* Java 11
* Maven

## Local setup
### Clone repo and install dependencies
```sh
$ git clone https://github.com/robinsadeghpour/springbootapp.git
$ cd springbootapp
$ mvn clean install
```

### Run Service
```sh
$ mvn spring-boot:run
```

## Docker Image
### Pull and run Docker Image
```sh
$ docker pull robinsadeghpour/springbootapp:latest
$ docker run robinsadeghpour/springbootapp:latest
```