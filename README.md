# Docker-Practical-Assignment
## 📌 MCQ–1
### Question

**You pull an image from Docker Hub and create a container. After stopping the container, you start it again and notice the data inside the container is still available. What is the correct reason?**

### Practical Steps:
```
docker pull ubuntu
docker run -it --name mcq1_container ubuntu
mkdir /testdata
echo "Docker MCQ1 Data" > /testdata/file.txt
cat /testdata/file.txt
exit
docker stop mcq1_container
docker start mcq1_container
docker exec -it mcq1_container bash
cat /testdata/file.txt

```
**📸 Screenshots:**

**![](/img/Screenshot%20(1016).png)**
**![](/img/Screenshot%20(1017).png)**

### Answer:

- B. The container was restarted, not recreated

Explanation:
-Docker preserves container data when the same container is  restarted because its writable layer is not deleted.

## 📌 MCQ–2
### Question

**You run a container in detached mode and map a port, but the application is not accessible in the browser. Which is the most likely reason?**

### Practical Steps:

```
docker run -d -p 8080:80 nginx
docker ps

```
**📸 Screenshots:**

**![](/img/Screenshot%20(1018).png)**
**![](/img/Screenshot%20(1019).png)**

### Answer:

- B. The application inside the container is listening on a different port

Explanation:
-If the application does not listen on the mapped internal port, the service will not be accessible.

## 📌 MCQ–3
### Question

**You delete a container, but the image used to create it still exists locally. Why does this happen?**

### Practical Steps:

```
docker run --name test ubuntu
docker rm test
docker images
```

**📸 Screenshots:**

**![](/img/Screenshot%20(1020).png)**

### Answer

- B. Images and containers are separate entities

## 📌 MCQ–4
### Question

**You modify a file inside a running container. After creating a new container from the same image, the changes are missing. What is the explanation?**

### Practical Steps:

```
docker run -it ubuntu
echo "data" > file.txt
exit
docker run -it ubuntu
ls
```

**📸 Screenshots:**
**![](/img/Screenshot%20(1021).png)**

### Answer

- C. Image was not rebuilt

## 📌 MCQ–5
### Question

**You want to monitor CPU and memory usage of running containers. Which Docker feature should you use?**

### Practical Steps:

```

docker stats

```
### Practical Steps:

**![](/img/Screenshot%20(1022).png)**

### Answer

- C. Docker stats

## 📌 MCQ–6
### Question

**You try to delete a Docker image but get an error stating it is in use. What does this mean?**

### Practical Steps:

```
docker run -d nginx
docker rmi nginx

```
**📸 Screenshots:**

**![](/img/Screenshot%20(1023).png)**

### Answer

- B. The image is used by a running or stopped container

## 📌 MCQ–7
### Question

**Multiple containers are created from the same image. You update one container. What happens to the other containers?**

### Practical Steps:
```
docker run -it --name c1 ubuntu
docker run -it --name c2 ubuntu

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1024).png)**

### Answer

- C. Other containers remain unchanged


## 📌 MCQ–8
### Question

**You commit a running container into a new image. What will the new image contain?**

### Practical Steps:
```
docker commit c1 myimage:v1
docker images

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1025).png)**

### Answer

- C. All filesystem changes made inside the container

## 📌 MCQ–9
### Question

**You push an image to Docker Hub but cannot see it publicly. What is the most likely reason?**

### Practical Steps:
```
docker push username/image:v1

```

### Answer

- B. Repository is private

## 📌 MCQ–10
### Question

**After restarting the Docker service, all containers are stopped but still exist. Why does this happen?**

### Practical Steps:
```
docker ps -a

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1026).png)**

### Answer

- B. Containers persist unless explicitly removed

## 📌 Scenario-1: Modify an Existing Image and Publish It
### Question

**Select an official image from Docker Hub, modify it, create a new image, push it to Docker Hub, pull it again, and verify the changes.**

### Practical Execution:

**Step 1: Pull an official image**
```
docker pull ubuntu
```
**Step 2: Create and run container**
```
docker run -it --name scenario1_container ubuntu

```
**Step 3: Modify the container (inside container)**
```
mkdir /scenario1
echo "Scenario 1 Docker Data" > /scenario1/info.txt
cat /scenario1/info.txt
exit

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1027).png)**

**Step 4: Create a new image from the container**
```
docker commit scenario1_container chopadevivek07/ubuntu-scenario1:v1

```

**Step 5: Push the image to Docker Hub**
```
docker push chopadevivek07/ubuntu-scenario1:v1

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1028).png)**

**Step 6: Remove local container**
```
docker rm scenario1_container
```

**Step 7: Pull the image again**
```
docker pull chopadevivek07/ubuntu-scenario1:v1

```
**Step 8: Run container and verify data**
```
docker run -it chopadevivek07/ubuntu-scenario1:v1
cat /scenario1/info.txt

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1029).png)**

### Answer / Conclusion

**The Docker image was successfully modified, committed, pushed to Docker Hub, pulled again, and verified with custom data.**

## 📌 Scenario–2: Create an Image From Scratch Using Dockerfile
### Question

**Create a Docker image using a Dockerfile, install an application, create a directory and file, build the image, push it to Docker Hub, pull it again, and verify functionality.**

### Practical Execution:

**Step 1: Create project directory**
```
mkdir scenario2
cd scenario2

```
**Step 2: Create Dockerfile**
```
nano Dockerfile

```
- Dockerfile content:
```
FROM ubuntu
RUN apt update && apt install -y nginx
RUN mkdir /scenario2
RUN echo "Scenario 2 Dockerfile Image" > /scenario2/info.txt
CMD ["nginx", "-g", "daemon off;"]
```

**Step 3: Build Docker image**
```
docker build -t chopadevivek07/scenario2-image:v1 .

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1032).png)**

**Step 4: Run container from image**
```
docker run -d --name scenario2_container -p 8081:80 chopadevivek07/scenario2-image:v1

```

**Step 5: Access container and verify**
```
docker exec -it scenario2_container bash
cat /scenario2/info.txt
nginx -v
exit

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1033).png)**

**Step 6: Push image to Docker Hub**
```
docker push chopadevivek07/scenario2-image:v1

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1034).png)**

**Step 7: Run container and re-verify**
```
docker run -it chopadevivek07/scenario2-image:v1 bash
cat /scenario2/info.txt

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1035).png)**

### Answer / Conclusion

**The Docker image was successfully created using a Dockerfile, pushed to Docker Hub, pulled again, and verified with installed application and custom file.**

## 📌 Scenario–3: Container Management Using Docker Compose
### Question

**Manage containers using Docker Compose by creating a service, starting it, stopping it, and removing all containers.**

### Practical Execution:

**Step 1: Create project directory**
```
mkdir scenario3
cd scenario3

```
**Step 2: Create docker-compose.yml file**
```
nano docker-compose.yml

```
- docker-compose.yml content:
```
version: '3'
services:
  web:
    image: nginx
    container_name: nginx_compose_container
    ports:
      - "9090:80"

```
**📸 Screenshots:**
**![](/img/Screenshot%20(1038).png)**
**![](/img/Screenshot%20(1039).png)**

**Step 5: Stop services using Docker Compose**
```
docker-compose down

```
**Step 6: Verify containers are removed**
```
docker ps -a

```

**📸 Screenshots:**
**![](/img/Screenshot%20(1041).png)**

## Answer / Conclusion

**Docker Compose successfully managed the container lifecycle.
The service was started, verified, stopped, and removed using Docker Compose commands.**

## ✅ Conclusion

All Docker practical tasks were successfully completed using hands-on execution on a Linux system.
Docker concepts such as images, containers, data persistence, port mapping, resource monitoring, image management, and container lifecycle were practically verified through MCQs.

An existing Docker image was modified, committed, pushed to Docker Hub, pulled again, and verified to ensure image customization and portability.
A Docker image was also created from scratch using a Dockerfile by installing an application, creating files, and validating the build process.

Additionally, Docker Compose (v2) was used to manage container services, including starting, stopping, and removing containers using a declarative configuration file.

All commands were executed practically, and screenshots were captured at each major step as proof of execution.
This assignment provided a clear understanding of Docker fundamentals, image creation, container management, and real-world DevOps practices. 

### Submitted by:
**Name: Vivek  Chopde**