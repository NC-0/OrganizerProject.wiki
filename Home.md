## Welcome to the OrganizerProject wiki!

**Required software:**

1. Oracle 11 xe
2. Tomcat 8
3. Java 1.7

**Preparation install**

1. Create database "organizer"
2. Grant permissions to database: "resource,connect,create trigger,administer database trigger,create session,create job"
3. Run script "TableStructure_code.sql"
4. Configure tomcat catalina.bat file, in section %LOGGING_MANAGER% add: "-Duser.language=en -Duser.region=US"
5. Configure tomcat server.xml file, enable SSL to port "8443" and scheme "https"
6. Add to resource folder these libs : bootstrap, jquery, fullcalendar
7. Build with maven
8. Install

