# How to use forked version of Hazelcast

You can use JitPack to use the artifacts of forked Hazelcast.
See details: [JitPack page](https://jitpack.io/#necposs/hazelcast)

## Modify your pom.xml

Add the Jitpack repository to your pom.xml

```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

Add dependency.

```xml
	<dependency>
	    <groupId>com.github.necposs.hazelcast</groupId>
	    <artifactId>hazelcast</artifactId>
	    <version>v5.4.0-patch1</version>
	</dependency>
```

And you need to exclude original hazelcast, for example:

```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-hazelcast</artifactId>
        <exclusions>
            <exclusion>
                <groupId>com.hazelcast</groupId>
                <artifactId>hazelcast</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```
