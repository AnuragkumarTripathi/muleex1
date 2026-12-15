# Hello World – Mule 4

Run in Anypoint Studio: import this folder, then Run As > Mule Application.
Open http://localhost:8081/hello  ->  Hello World

Or with Maven:
    mvn clean package
    cp target/hello-world-1.0.0-SNAPSHOT-mule-application.jar $MULE_HOME/apps/
    $MULE_HOME/bin/mule
