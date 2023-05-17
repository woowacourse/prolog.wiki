

### 준비물
- docker, intellij

- 백엔드 크루분들이 로컬 환경에서 Prolog 백엔드 서버를 띄울 때 사용하면 좋은 방법입니다.  
- Intellij가 없는 환경이나 혹은 도커 + 쉘 스크립트를 통해 띄워보고 싶다면 [이 글](https://github.com/woowacourse/prolog/wiki/docker-compose%EB%A5%BC-%ED%86%B5%ED%95%B4-%EB%A1%9C%EC%BB%AC%EC%97%90%EC%84%9C-%EC%89%BD%EA%B2%8C-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%8B%A4%ED%96%89%ED%95%B4%EB%B3%B4%EA%B8%B0#%EB%82%98%EB%8A%94-%EC%9D%B4%EB%A0%87%EA%B2%8C-%ED%95%B4%EC%84%9C-%ED%95%B4%EA%B2%B0%ED%96%88%EB%8B%A4-)을 참고해주시면 좋을 것 같아요!


---

### docker-compose 실행하기

- terminal에서 `docker` 폴더가 있는 곳으로 이동 (/prolog/backend/docker)
- ls로 docker-compose.yml 있는지 체크
    
<img width="300" alt="스크린샷 2023-05-17 오후 6 12 12" src="https://github.com/woowacourse/prolog/assets/46810837/0e4ca338-d161-4d52-b675-6f61dd04f7ad"> 
  


- 실행해보기
- `docker-compose up -d`
 
<img width="300" alt="스크린샷 2023-05-17 오후 6 13 12" src="https://github.com/woowacourse/prolog/assets/46810837/4fed7a23-7520-41dd-a915-13198398bc0b">
  

- **도커 컨테이너가 정상적으로 실행되는지 확인**
- `docker ps -a`
 
<img width="1178" alt="스크린샷 2023-05-17 오후 6 13 48" src="https://github.com/woowacourse/prolog/assets/46810837/24d8bdee-c464-4e0f-b6b2-08aa72c0acd0">
   
    
- 이때, 로컬에서 13306번 포트나 9200 포트를 이미 사용하고 있다면 해당 포트를 사용하는 프로그램 종료 후 재실행
- STATUS 항목에서 **Up xx minutes 뜨는지 확인**


---

### Flyway migrate 작업 진행하기

- `gradlew`가 있는 위치로 이동 (/prolog/backend)
<img width="500" alt="스크린샷 2023-05-17 오후 6 16 11" src="https://github.com/woowacourse/prolog/assets/46810837/46b9d59f-0cd4-4220-83c8-928c5159ecd4">


- `gradlew flywayMigrate` 실행
<img width="600" alt="스크린샷 2023-05-17 오후 6 17 05" src="https://github.com/woowacourse/prolog/assets/46810837/ba2a3814-b58b-4c4d-b278-9c2aef77758f">

- **BUILD SUCCESSFUL**이 뜨는지 확인
- 실패했다면 아직 DB docker가 완전히 띄워지지 않은 상태이기 때문에 재시도해주시면 됩니다.

---

### Database 체크

- 접속 URL
    - `jdbc:mysql://localhost:13306/prolog?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Seoul`
- User / password
    - root / root

- **테이블 생성 확인 (어떤 툴이든 상관 없습니다~)**
   
<img width="294" alt="스크린샷 2023-05-17 오후 6 27 13" src="https://github.com/woowacourse/prolog/assets/46810837/b8425517-c2d4-4d04-9ba3-125218954299">


---

### Intellij에서 Active Profile 설정

- 상위 헤더에서 ‘**PrologApplication**’ 옆의 화살표 클릭
<img width="661" alt="스크린샷 2023-05-17 오후 6 18 05" src="https://github.com/woowacourse/prolog/assets/46810837/e28d3b0a-644a-4181-bb04-6735044a1f1f">


- `Edit Configurations` 클릭
<img width="518" alt="스크린샷 2023-05-17 오후 6 18 24" src="https://github.com/woowacourse/prolog/assets/46810837/9946b442-dbc3-4f34-a2c2-4f03169aee40">


- **Active Profiles**란에 `local` 입력 후 apply → OK
<img width="1031" alt="스크린샷 2023-05-17 오후 6 18 40" src="https://github.com/woowacourse/prolog/assets/46810837/58ae6db3-4deb-4eeb-b712-512feeba16a8">

---

### **서버 실행**

- The following profiles are active ‘local’인지 체크
<img width="855" alt="스크린샷 2023-05-17 오후 6 22 01" src="https://github.com/woowacourse/prolog/assets/46810837/e1b8d74d-b8bc-4736-a7cb-367ba490d683">

- Tomcat initialized with port(s): 8080 (http)인지 체크
<img width="737" alt="스크린샷 2023-05-17 오후 6 22 42" src="https://github.com/woowacourse/prolog/assets/46810837/efe3d79b-a583-4296-ba23-60be4288a697">


- Completed initialization in 1 ms가 뜨면 성공
<img width="1395" alt="스크린샷 2023-05-17 오후 6 19 15" src="https://github.com/woowacourse/prolog/assets/46810837/d0c97615-9dce-40bd-bbc3-ca46c32c9cdd">

- localhost:8080/index.html 접속 후 Rest-docs 잘 나오는지 확인

<img width="1465" alt="스크린샷 2023-05-17 오후 6 24 33" src="https://github.com/woowacourse/prolog/assets/46810837/6e7a8a76-9981-4e41-886e-d3d5098448bd">

- 그럼 이제 즐거운 개발하시면 됩니다 😊

