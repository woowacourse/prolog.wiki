## Dockerfile

```java
FROM openjdk:11 as build
ARG JAR_FILE=build/libs/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-Dspring.profiles.active=local","-jar","/app.jar"]
```

## docker-compose.yml

```java
version: "3.8"
services:

  db:
    platform: linux/amd64
    image: library/mysql:8.0.28
    container_name: prolog-local-db
    restart: always
    ports:
      - 13306:3306
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: prolog
      MYSQL_PASSWORD: root
      TZ: Asia/Seoul
    command: ["mysqld", "--character-set-server=utf8mb4", "--collation-server=utf8mb4_general_ci"]
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.14.0
    container_name: elasticsearch
    restart: always
    ports:
      - "9200:9200"
    environment:
      - "discovery.type=single-node"
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"

  app:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    ports:
      - 8080:8080
```

## 명령어

`./gradlew build -x test -x documentationTest -x acceptanceTest` 

가끔 asciidoctor(rest docs) 관련 빌드가 실패하면 -x asciidoctor 추가하면 됩니다.

`cd docker`

docker 디렉토리를 들어갑니다.

`docker-compose up -d`

docker-compose 를 실행시킵니다.

스프링이 이제 DB 테이블이 없어서 schema 관련 exception 발생해서 컨테이너 안뜹니다.

`cd ..`

gradlew 있는 디렉토리로 이동합니다.

`./gradlew flywayMigrate`

이때 DB가 뜨는게 조금 많이 느립니다.

아래 로그가 나올 때까지는 계속 시도해야합니다.

![image](https://github.com/woowacourse/prolog/assets/62413589/e41c0b45-3b15-44db-a869-138a752ffc80)

docker desktop 들어가서 스프링 다시 재생

![image](https://github.com/woowacourse/prolog/assets/62413589/79c371d4-cf44-45bb-a9d0-d868b17bd3f6)


[localhost](http://localhost/) 8080 고고

![image](https://github.com/woowacourse/prolog/assets/62413589/146848ae-120a-4e47-a660-6b80c735ef73)


## 나는 이렇게 해서 해결했다 !!

### 문제

### 해결 방법
