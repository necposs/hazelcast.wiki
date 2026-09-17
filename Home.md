# How to use forked version of Hazelcast

Add jitpack repository to your pom.xml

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
	    <groupId>com.github.necposs</groupId>
	    <artifactId>hazelcast</artifactId>
	    <version>v5.4.0-patch1</version>
	</dependency>
```