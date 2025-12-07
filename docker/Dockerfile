FROM tomcat:9.0-jdk8

LABEL maintainer="mohdsameer14.ms@gmail.com"

# Remove the default useless apps to keep it clean
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy sample.war into the Tomcat webapps folder
COPY sample.war /usr/local/tomcat/webapps/ROOT.war

# Expose port 8080 EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]