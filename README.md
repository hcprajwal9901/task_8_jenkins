# 🧩 Task 8 – Run a Simple Java Maven Build Job in Jenkins

## 📘 Objective

Learn how to configure **Jenkins** to build a simple **Java application** using **Maven** — your first practical step into CI/CD automation.

---

## 🛠 Tools Used

* **Jenkins** (LTS version, running in Docker)
* **Java JDK 8 / 11**
* **Apache Maven**
* **Git + GitHub**

---

## 📁 Project Structure

```
hello-java-maven/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── HelloWorld.java
```

### **HelloWorld.java**

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Jenkins + Maven!");
    }
}
```

### **pom.xml**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 🚀 Jenkins Setup

### 1️⃣ Start Jenkins via Docker

```bash
docker run -d -p 8080:8080 -p 50000:50000 --name jenkins jenkins/jenkins:lts
```

Access Jenkins at → [http://localhost:8080](http://localhost:8080)

---

### 2️⃣ Configure Tools in Jenkins

* **Manage Jenkins → Global Tool Configuration**

  * Add Maven (e.g., `Maven 3.8.6`, install automatically)
  * Ensure Java JDK is configured

---

### 3️⃣ Create a Freestyle Job

1. Click **New Item → Freestyle Project**
2. Name it `Hello-Java-Maven`
3. Under **Source Code Management**, select **Git**

   * Repository URL: `https://github.com/hcprajwal9901/task_8_jenkins.git`
   * Branch: `main`
4. Under **Build**, click **Add build step → Invoke top-level Maven targets**

   * **Maven Version:** `Maven-3.8.6`
   * **Goals:** `clean package`
5. Save and click **Build Now**

---

## ✅ Expected Output

In ** Downloaded from central: https://repo.maven.apache.org/maven2/com/github/luben/zstd-jni/1.5.5-11/zstd-jni-1.5.5-11.jar (6.8 MB at 5.4 MB/s)
[INFO] Building jar: /var/jenkins_home/workspace/Hello-Java-Maven/target/hello-1.0.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  15.462 s
[INFO] Finished at: 2025-10-30T07:25:48Z
[INFO] ------------------------------------------------------------------------
Finished: SUCCESS **, you should see:

```
[INFO] BUILD SUCCESS
```

A JAR file (`hello-1.0.jar`) will be created inside `target/`.

---

## 📸 Deliverables

* ![alt text](<Screenshot 2025-10-30 130921.png>)
* ![alt text](<Screenshot 2025-10-30 130958.png>)

---

## 💡 Troubleshooting

| Issue                                 | Fix                                                               |
| ------------------------------------- | ----------------------------------------------------------------- |
| `port 8080 already in use`            | Stop old Jenkins container or use another port (`-p 9090:8080`)   |
| `no POM in this directory`            | Ensure repo is cloned correctly; `pom.xml` exists at project root |
| `Couldn't find any revision to build` | Change branch name from `master` to `main` in Jenkins config      |

---

## 🏁 Outcome

By completing this task, you’ve learned to:

* Run Jenkins in Docker
* Configure Java & Maven tools
* Clone a GitHub repo and build it via Maven
* Interpret Jenkins build logs and ensure successful builds

---

**Author:** H C Prajwal
**Task:** 8 – CI/CD Basics with Jenkins and Maven
