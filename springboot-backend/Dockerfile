FROM amazoncorretto:11

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8070

CMD ["java", "-jar", "app.jar"]
