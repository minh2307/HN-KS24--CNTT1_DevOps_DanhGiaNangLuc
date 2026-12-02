FROM gradle:8.10.2-jdk17-alpine AS builder
WORKDIR /workspace

COPY --chown=gradle:gradle build.gradle settings.gradle ./
COPY --chown=gradle:gradle gradle ./gradle
COPY --chown=gradle:gradle src ./src

RUN gradle bootJar --no-daemon && \
    jlink \
      --add-modules java.base,java.compiler,java.desktop,java.instrument,java.logging,java.management,java.naming,java.net.http,java.prefs,java.rmi,java.scripting,java.security.jgss,java.security.sasl,java.sql,java.sql.rowset,java.transaction.xa,java.xml,jdk.crypto.ec,jdk.jfr,jdk.management,jdk.naming.dns,jdk.unsupported \
      --strip-debug \
      --no-man-pages \
      --no-header-files \
      --compress=2 \
      --output /tmp/jre

FROM alpine:3.21
WORKDIR /app

ENV JAVA_HOME=/opt/jre
ENV PATH="$JAVA_HOME/bin:$PATH"

RUN apk add --no-cache ca-certificates && \
    addgroup -S shop && adduser -S -G shop shop

COPY --from=builder /tmp/jre /opt/jre
COPY --from=builder --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]