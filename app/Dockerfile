FROM gradle:8-jdk17 AS build
WORKDIR /workspace
COPY . .
RUN sh ./gradlew --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shoplite && adduser -S -G shoplite shoplite
COPY --from=build /workspace/build/libs/shoplite.jar /app/shoplite.jar
USER shoplite
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]