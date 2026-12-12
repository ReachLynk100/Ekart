FROM eclipse-temurin:8-jre

RUN groupadd --system appgroup && \
    useradd --system --gid appgroup --home-dir /usr/src/app appuser

WORKDIR /usr/src/app

COPY --chown=appuser:appgroup \
    target/shopping-cart-0.0.1-SNAPSHOT.jar app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
