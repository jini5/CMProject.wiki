## 어려웠던 부분


#### Git Action을 사용하여 CI/CD 하기
spring boot의 jar 파일은 aws에 바로 올릴수 없기 때문에, 파일을 압축해서(zip) aws의 s3에 올린 후,
ec2에서 s3에 있는 zip 파일을 가지고 압축해제한 후, 자동 배포를 하는 파이프라인을 구축해야했다.


참고. https://be-developer.tistory.com/51



## 처음 사용해본 부분

#### 민감 파일 숨기기
git action을 구현 한 후, application.properties 파일을 public에 올리지 않기 위해 git secret을 사용하였다.
[순서]
1. git action에서 파일을 빌드하고 s3 버킷에 빌드 파일을 올리기 전에 github secrets 에 해당 파일에 들어갈 내용을 미리 넣는다.
2. /src/main/resources 위치에 application.properties 파일을 생성
3. 그 안에 secrets에 담았던 파일 내용을 집어넣는다.
4. 기존 workflow 파일에서
- run: touch ./src/main/resources/application.properties
- run: echo "${{ secrets.APPLICATION }}" > ./src/main/resources/application.properties
- run: cat ./src/main/resources/application.properties
추가 한다.