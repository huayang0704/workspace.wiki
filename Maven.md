***

* 生成web项目
  * mvn archetype:generate -DgroupId=com.yiben -DartifactId=yibenshow -DarchetypeArtifactId=maven-archetype-webapp -DinteractivMode=false

* 安装jar包
  *  mvn install:install-file -Dfile=hive-exec-0.13.1.jar -DgroupId=org.apache.hive -DartifactId=hive-exec -Dversion=0.13.0 -Dpackaging=jar

***