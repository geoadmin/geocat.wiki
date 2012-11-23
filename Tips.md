#### Faster Application startup
To speed up startup of geocat run application with:
    bin/start.sh -o -DskipTests

#### Minifying scripts quickly
    cd web-client
    mvn prepare-package -o
    cd ../web
    mvn prepare-package -o -DskipTests
