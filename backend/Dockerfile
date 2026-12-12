FROM azul/zulu-openjdk-alpine:25.0.5.1-jre@sha256:55ff6bddbb2ccb3b23cdbeec56add024fa7bc024f5f90f2c9b6fd64b2b53ab22
WORKDIR /app
COPY ./build/libs/kod-game-server-*.jar kod-game-server.jar
EXPOSE 8080
CMD ["java", "-jar", "kod-game-server.jar", "--spring.profiles.active=prod"]
