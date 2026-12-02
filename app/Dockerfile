
# Giai đoạn 1: Build ứng dụng bằng Gradle và JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build

WORKDIR /home/gradle/project

# Sao chép mã nguồn vào container build
COPY --chown=gradle:gradle . .

# Build file JAR, bỏ qua test vì test sẽ được chạy ở CI
RUN gradle bootJar --no-daemon

# Giai đoạn 2: Chỉ chứa JRE 17 và file JAR
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Tạo user thường để chạy ứng dụng
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Sao chép file JAR từ giai đoạn build
COPY --from=build /home/gradle/project/build/libs/*.jar app.jar

# Chuyển quyền sở hữu file cho user thường
RUN chown appuser:appgroup app.jar

# Chạy container bằng user thường
USER appuser

EXPOSE 8080

# Healthcheck sử dụng wget, không cần curl
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD wget -q -O /dev/null http://localhost:8080/actuator/health || exit 1

# Khởi chạy ứng dụng
ENTRYPOINT ["java", "-jar", "app.jar"]
