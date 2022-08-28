To run the application from intellij/your local machine - change spring.data.mongodb.host from mongo to localhost in application.properties and use docker to build the database container

To run the application in docker - simply build the app (.\mvnw clean package -DskipTests) and use docker-compose up inside the root folder