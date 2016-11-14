***

1. 功能：将hive数据发送到kafka中
2. 注意：多表关联时将最终的数据写到一张表中，然后调用udf函数处理，比直接调用udf函数效率高很多
3. 代码
  * CSTHiveToKafka.java
```
import cst.stream.tool.DBTools;
import kafka.javaapi.producer.Producer;
import kafka.producer.KeyedMessage;
import org.apache.hadoop.hive.ql.exec.UDFArgumentException;
import org.apache.hadoop.hive.ql.exec.UDFArgumentLengthException;
import org.apache.hadoop.hive.ql.metadata.HiveException;
import org.apache.hadoop.hive.ql.udf.generic.GenericUDF;
import org.apache.hadoop.hive.serde2.objectinspector.ObjectInspector;
import org.apache.hadoop.hive.serde2.objectinspector.primitive.PrimitiveObjectInspectorFactory;

/**
 * Created by huayang on 16/11/3.
 */
public class CSTHiveToKafka extends GenericUDF {

    private transient ObjectInspector[] argumentOIs;
    private static Producer<String, String> producer = null;
    private static String topic = null;
    private static StringBuffer buffer = null;

    @Override
    public ObjectInspector initialize(ObjectInspector[] args)
            throws UDFArgumentException {
        if (args.length < 1) {
            throw new UDFArgumentLengthException(
                    "The args at least 1");
        }
        producer = DBTools.getProducer();
        topic = DBTools.getOpenTopic();
        argumentOIs = args;
        buffer = new StringBuffer();
        return PrimitiveObjectInspectorFactory.javaStringObjectInspector;
    }

    @Override
    public Object evaluate(DeferredObject[] args) throws HiveException {
        try {
            buffer.setLength(0);
            if (args != null && args.length > 0) {
                for (DeferredObject def : args) {
                    if (def == null || def.get() == null || "".equals(def.get().toString().trim())) {
                        buffer.append(" " + ",");
                    } else {
                        buffer.append(def.get().toString());
                        buffer.append(",");
                    }
                }
                buffer.deleteCharAt(buffer.length() - 1);
                producer.send(new KeyedMessage<String, String>(topic, buffer.toString()));
                System.out.println("send kafka:" + buffer.toString());
            }
        } catch (Exception e) {
            buffer.append(e.toString());
        }

        return buffer.toString();
    }

    @Override
    public String getDisplayString(String[] args) {
        return "hive2kafka";
    }
}

```

  * DBTool.java（kafka地址等参数使用的zk配置文件，可以根据自己需求直接填写）
```
package cst.stream.tool;

import com.cst.config.client.ConfigClient;
import kafka.javaapi.producer.Producer;
import kafka.producer.ProducerConfig;
import org.apache.commons.dbcp.BasicDataSource;
import redis.clients.jedis.HostAndPort;
import redis.clients.jedis.JedisCluster;

import java.util.HashSet;
import java.util.Properties;
import java.util.Set;

import static cst.stream.common.Constants.*;

public class DBTools {
	private static JedisCluster jedis;
	private static Properties prop;
	private static BasicDataSource dataSource;
	private static Producer<String, String> producer;
	private static String openTopic;

	static{
		ConfigClient config=new ConfigClient();
		config.setEnableUsing(CONF_ALLOWTMP);
		prop=new Properties();
		config.setZookeeperUrl(CONF_ZOOKEEPERS);
		config.setLevels(CONF_LEVELS);
		config.setConfigFilename(CONF_FILENAME);
		config.start();
		//load properties
		config.loadProperties(prop);
		config.stop();

		//redis
		Set<HostAndPort> hosts=new HashSet<>();
		String redisHosts=getProp().getProperty("storm.rediscluster");
		for(String str : redisHosts.split(",")){
			if(str!=null){
				String[] hp=str.split(":");
				hosts.add(new HostAndPort(hp[0],Integer.valueOf(hp[1])));
			}
		}
		jedis=new JedisCluster(hosts);

		//初始化连接池
		dataSource=new BasicDataSource();
		dataSource.setDriverClassName(prop.getProperty("storm.mysql.class"));
		dataSource.setUrl(prop.getProperty("storm.mysql.url"));
		dataSource.setUsername(prop.getProperty("storm.mysql.user"));
		dataSource.setPassword(prop.getProperty("storm.mysql.pwd"));
		dataSource.setInitialSize(Integer.valueOf(prop.getProperty("storm.mysql.initSize")));//设置初始化连接数量
		dataSource.setMaxActive(Integer.valueOf(prop.getProperty("storm.mysql.maxactive")));//设置最大存活数
		dataSource.setMaxIdle(Integer.valueOf(prop.getProperty("storm.mysql.maxidle")));//设置最大闲置数
		dataSource.setRemoveAbandoned(true);
		dataSource.setRemoveAbandonedTimeout(20);
		dataSource.setMinEvictableIdleTimeMillis(30 * 1000);//设置空闲连接30秒后释放
		dataSource.setTimeBetweenEvictionRunsMillis(30 * 1000);//30秒检测一次是否有死掉的连接
		dataSource.setValidationQuery("SELECT 1");
		dataSource.setTestOnBorrow(true);
		dataSource.setTestWhileIdle(true);

		//kafka
		Properties props = new Properties();
		props.put("metadata.broker.list", prop.getProperty("sender.gatherData.brokerlist"));
		props.put("serializer.class", "kafka.serializer.StringEncoder");
		props.put("request.required.acks", prop.getProperty("sender.acker"));
		ProducerConfig configs = new ProducerConfig(props);
		producer = new Producer<String, String>(configs);

		openTopic = prop.getProperty("sender.open.synchomedata", "open.sysc.home");

	}

	public static JedisCluster getJedis(){
		return jedis;
	}
	public static Properties getProp(){
		return prop;
	}
	public static BasicDataSource getDataSource(){
		return dataSource;
	}
	public static Producer<String, String> getProducer(){
		return producer;
	}
	public static String getOpenTopic(){
		return openTopic;
	}
}

```

  * pom.xml

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>cst.stream.hive</groupId>
    <artifactId>hivetool</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <name>cst-stream-stat_api</name>
    <url>http://maven.apache.org</url>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <maven.compiler.source>1.7</maven.compiler.source>
        <maven.compiler.target>1.7</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.9</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
            <version>3.0.0</version>
        </dependency>

        <dependency>
            <groupId>commons-dbcp</groupId>
            <artifactId>commons-dbcp</artifactId>
            <version>1.4</version>
        </dependency>

        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.6</version>
        </dependency>

        <dependency>
            <groupId>net.minidev</groupId>
            <artifactId>json-smart</artifactId>
            <version>2.1.1</version>
        </dependency>

        <dependency>
            <groupId>org.apache.hadoop</groupId>
            <artifactId>hadoop-client</artifactId>
            <version>2.2.0</version>
        </dependency>

        <dependency>
            <groupId>org.apache.hive</groupId>
            <artifactId>hive-exec</artifactId>
            <version>0.13.0</version>
        </dependency>

        <dependency>
            <groupId>org.apache.kafka</groupId>
            <artifactId>kafka_2.11</artifactId>
            <version>0.9.0.1</version>
            <exclusions>
                <exclusion>
                    <artifactId>slf4j-log4j12</artifactId>
                    <groupId>org.slf4j</groupId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>org.apache.kafka</groupId>
            <artifactId>kafka-clients</artifactId>
            <version>0.9.0.1</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.5.5</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>cst.stream.open.CSTHiveToKafka</mainClass>
                        </manifest>
                    </archive>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                </configuration>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>

```



***