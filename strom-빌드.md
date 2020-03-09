## Setup Environment
```sh
mkdir workspace/storm/starter
cd workspace/storm/starter
curl -X GET "https://raw.githubusercontent.com/apache/storm/v2.1.0/examples/storm-starter/pom.xml" > pom.xml
mvn clean install -DskipTests=true
```

## Packaging
```sh
mvn pacakage
```