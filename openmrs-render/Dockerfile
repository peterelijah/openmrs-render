# Base image with Tomcat and Java 11
FROM tomcat:9-jdk11

# Remove default ROOT app
RUN rm -rf /usr/local/tomcat/webapps/*

# Create folder for OpenMRS config
RUN mkdir -p /usr/local/tomcat/.OpenMRS

# Copy database config
COPY openmrs-runtime.properties /usr/local/tomcat/.OpenMRS/openmrs-runtime.properties

# Download the latest OpenMRS WAR automatically
ADD https://downloads.openmrs.org/releases/platform/latest/openmrs.war /usr/local/tomcat/webapps/ROOT.war

# Expose Tomcat port
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]

