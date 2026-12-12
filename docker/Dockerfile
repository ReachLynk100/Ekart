# 1. Base Image
FROM openjdk:8u151-jdk-alpine3.7

# 2. Application Port
EXPOSE 8070

# 3. Environment Variable
ENV APP_HOME=/usr/src/app

# 4. Create a dedicated non-root user
RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

# 5. Set Working Directory
WORKDIR $APP_HOME

# 6. Copy Application JAR with correct ownership
COPY --chown=appuser:appgroup \
    target/shopping-cart-0.0.1-SNAPSHOT.jar app.jar

# 7. Run application as non-root user
USER appuser

# 8. Start Java Application
ENTRYPOINT ["java", "-jar", "app.jar"]
