# Stage 1: Build
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN apk add --no-cache openssl curl
COPY --from=build /app/target/*.jar app.jar

EXPOSE 9000

ENTRYPOINT ["sh", "-c", "mkdir -p keys && if [ ! -f keys/private.pem ] || [ ! -f keys/public.pem ]; then openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out keys/private.pem && openssl rsa -pubout -in keys/private.pem -out keys/public.pem; fi && exec java -jar app.jar"]
