FROM adoptopenjdk/openjdk11:x86_64-windows-jre-11.0.4_11

WORKDIR /
COPY target/giragen-generator-shaded.jar giragen-generator.jar
ENTRYPOINT ["java", "-Dconfig.file=/opt/isel/thesis/impads/spds-benchmark/giragen/conf/application.conf", "-jar", "giragen-generator.jar"]