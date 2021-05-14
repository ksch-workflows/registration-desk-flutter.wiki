With the help of Code Charta it is possible to visualize the source code as a city.

## Dependencies

- [Docker](https://github.com/ksch-workflows/developer-guide/wiki/Docker)
- [Sonar Scanner](https://github.com/ksch-workflows/developer-guide/wiki/Sonar-Scanner)
- [Code Charta](https://github.com/ksch-workflows/developer-guide/wiki/Code-Charta)

### SonarCube analysis

With the help of the following commands it is possible 

```
docker run --env ES_JAVA_OPTS="-Xms1024m -Xmx1024m" -d -p 9000:9000 -p 9092:9092 \
  experimentalsoftware/sonarqube-dart:0.1
sonar-scanner -Dsonar.login=$SONAR_LOGIN -Dsonar.password=$SONAR_PASSWORD
ccsh sonarimport http://localhost:9000 registration_desk > /tmp/sonar.json
codecharta-visualization &
```