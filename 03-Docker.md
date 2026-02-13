### Docker Commands ###

1. **Build Docker image**

`docker build . -t <docker account username>/<image name>:<tag>`

eg: `docker build . -t chrystejon/accounts:latest`

2. **List all images**

`docker images`

3. **Inspect image**

`docker inspect image <image_id>`

4. **Run a Docker container from an image**

`docker run -p 8080:8080 <docker account username>/<image name>:<tag>`

eg: `docker run -p 8080:8080 chrystejon/accounts:latest`

**Note:** Add -d to run in detached mode

eg: `docker run -d -p 8080:8080 chrystejon/accounts:latest`

5. **List all containers**

`docker ps` - all running containers

`docker ps -a` - include stopped containers

6. **Stop and start a container**

`docker stop <container_id>` and `docker start <container_id>`

### Using Buildpacks ###

```
<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<image>
						<name>chrystejon/${project.artifactId}-ez:latest</name>
					</image>
					<excludes>
						<exclude>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
						</exclude>
					</excludes>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<configuration>
					<annotationProcessorPaths>
						<path>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
							<version>${lombok.version}</version>
						</path>
					</annotationProcessorPaths>
				</configuration>
			</plugin>
		</plugins>
	</build>
```

`mvn spring-boot:build-image`