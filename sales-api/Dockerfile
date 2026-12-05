FROM eclipse-temurin:25-jdk-alpine AS maven-build
WORKDIR /opt
COPY pom.xml ./pom.xml
COPY mvnw ./mvnw
COPY .mvn ./.mvn
RUN ./mvnw dependency:go-offline --no-transfer-progress --batch-mode
COPY src ./src
RUN ./mvnw package -DskipTests --no-transfer-progress --batch-mode

FROM eclipse-temurin:25-jre-alpine AS runtime
WORKDIR /opt
RUN adduser -D dockerUser
COPY --chmod=444 --from=maven-build /opt/target/sales-api.jar ./sales-api.jar
USER dockerUser
ENTRYPOINT ["java","-jar","sales-api.jar"]
