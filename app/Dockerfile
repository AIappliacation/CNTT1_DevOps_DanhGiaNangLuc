FROM gradle:8.10.2-jdk17-alpine AS build
USER root
WORKDIR /workspace
COPY . .
RUN ./gradlew bootJar --no-daemon
RUN jlink --add-modules ALL-MODULE-PATH --strip-debug --no-man-pages \
  --no-header-files --compress=2 --output /opt/java-minimal

FROM alpine:3.24
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
RUN apk add --no-cache ca-certificates wget \
  && addgroup -S spring \
  && adduser -S spring -G spring
WORKDIR /app
COPY --from=build /opt/java-minimal /opt/java-minimal
COPY --from=build --chown=spring:spring /workspace/build/libs/shoplite.jar /app/shoplite.jar
ENV JAVA_HOME=/opt/java-minimal
ENV PATH="${JAVA_HOME}/bin:${PATH}"
USER spring
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=45s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
