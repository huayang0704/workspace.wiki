<dependency>
<groupId>com.weibo</groupId>
<artifactId>kafka072</artifactId>
<version>0.7.2</version>
</dependency>
* mvn install:install-file -DgroupId=com.weibo -DartifactId=kafka072 -Dversion=0.7.2 -Dpackaging=jar -Dfile=kafka072-0.7.2.jar -DgeneratePom=true


推送jar包到maven库
VERSION='2.0.12'
mvn deploy:deploy-file -DgroupId=com.weibo.datasys -DartifactId=strategyapi -Dversion=${VERSION} -Dpackaging=jar -Dfile=/data1/software/dist/war/strategy_api/strategyapi-${VERSION}.war -DgeneratePom=true -Durl=http://maven.intra.weibo.com/nexus/content/repositories/releases -DrepositoryId=weibo.default