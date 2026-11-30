When an application works locally but fails inside Docker, I investigate systematically by comparing the local environment with the Docker environment, identifying differences in configuration, dependencies, networking, filesystem, and runtime behavior.

Here is my step-by-step debugging approach:

## 1. Check container status

First, I verify whether the container is running or exiting.

bash

```bash
docker ps -a
```

Then inspect its logs:

bash

```bash
docker logs <container_name>
```

For continuous logs:

bash

```bash
docker logs -f <container_name>
```

This helps identify startup errors, missing dependencies, configuration issues, or runtime exceptions.

## 2. Inspect the container

If the container is running, I enter it:

bash

```bash
docker exec -it <container_name> sh
```

Depending on the image, I can use Bash:

bash

```bash
docker exec -it <container_name> bash
```

Then I check:

bash

```bash
pwd
ls -la
env
```

I verify that the application files, environment variables, and required dependencies are available inside the container.

## 3. Check environment variables

One common reason is that environment variables available locally are missing inside Docker.

For example:

- Database connection URL
- API keys
- Application port
- Runtime environment
- Configuration file paths

Check:

bash

```bash
docker exec <container_name> printenv
```

Compare the Docker environment with the local `.env` configuration, without exposing secrets.

## 4. Check port mapping

The application might be running inside Docker but inaccessible from the host.

Check:

bash

```bash
docker ps
```

Verify the port mapping in your Docker command or Compose file.

Example:

yaml

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
```

Also ensure the application listens on `0.0.0.0`, not just `localhost` or `127.0.0.1`.

For example, in Node.js:

javascript

```javascript
app.listen(3000, "0.0.0.0");
```

## 5. Check dependencies and Dockerfile

Sometimes dependencies are installed locally but missing inside the container.

I inspect the Dockerfile:

dockerfile

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Things I verify:

- Correct base image and runtime version.
- All required dependencies are installed.
- Files are copied into the correct working directory.
- Build commands complete successfully.
- The correct startup command is configured.

## 6. Check Docker networking

If the application connects to a database or another service, networking might be the issue.

For example, `localhost` inside a container refers to that container itself, not another container.

Incorrect:

env

```env
DB_HOST=localhost
```

Correct when using Docker Compose:

env

```env
DB_HOST=db
```

Here, `db` is the database service name.

I also verify that both services are on the same Docker network.

## 7. Check file permissions and volumes

Applications sometimes fail because Docker cannot access required files.

I investigate:

bash

```bash
ls -la
```

Check permissions:

bash

```bash
id
```

Also inspect volume mounts:

bash

```bash
docker inspect <container_name>
```

A bind mount can overwrite files that were copied into the image during the build.

## 8. Rebuild the Docker image

Sometimes the container is using an outdated image or cached dependencies.

I rebuild without cache:

bash

```bash
docker compose down

docker compose build --no-cache

docker compose up
```

This ensures the latest source code and dependencies are included.

## 9. Check resource constraints

If the application exits unexpectedly, I check whether Docker is running out of memory or CPU.

bash

```bash
docker stats
```

I also inspect the container's exit code:

bash

```bash
docker inspect <container_name>
```

## My debugging checklist

| Area | What I investigate |
| --- | --- |
| Logs | Startup errors and exceptions |
| Environment | Missing environment variables |
| Dependencies | Missing packages or incompatible versions |
| Networking | Ports, DNS, database connectivity |
| Filesystem | Working directory, permissions, volumes |
| Dockerfile | Build steps and startup command |
| Resources | Memory and CPU limitations |
| Image | Stale builds and caching |

## Interview-ready answer

If this question is asked in a DevOps or Docker interview, I would answer:

"I would start by checking the container status and Docker logs to understand the exact error. Then I would enter the container and compare its environment with my local machine.

I would check environment variables, installed dependencies, file paths, permissions, port mapping, and network connectivity.

If the application connects to a database or another service, I would verify Docker networking and ensure that I'm using the correct service name instead of localhost.

Next, I would inspect the Dockerfile and Docker Compose configuration, check volume mounts, and rebuild the image without cache if necessary.

Finally, I would reproduce the issue, fix the root cause, and verify that the application works consistently inside Docker."

Key point: Don't randomly change Docker configurations. Start with logs, reproduce the failure, isolate the difference between local and container environments, and fix the root cause.

---

Here are the solutions to each common cause when an application works locally but fails inside Docker.

## Common Docker Issues and Solutions

### 1. Using localhost to refer to another container

Problem: Inside a container, `localhost` refers to the container itself, not another container.

Solution: Use the Docker Compose service name.

Incorrect:

properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
```

Correct:

properties

```properties
spring.datasource.url=jdbc:mysql://mysql-db:3306/mydb
```

Here, `mysql-db` is the database service name in Docker Compose.

### 2. Incorrect environment variables

Problem: Required environment variables are missing or have incorrect values.

Solution: Define them in `docker-compose.yml` or an environment file.

yaml

```yaml
services:
  app:
    environment:
      SPRING_PROFILES_ACTIVE: docker
      DB_HOST: mysql-db
      DB_PORT: 3306
```

Verify using:

bash

```bash
docker exec -it <container> printenv
```

### 3. Missing configuration files

Problem: Configuration files available locally are not copied into the Docker image.

Solution: Verify the Dockerfile's COPY instructions.

dockerfile

```dockerfile
WORKDIR /app

COPY application.properties /app/config/
COPY target/app.jar /app/app.jar
```

Alternatively, mount external configuration:

yaml

```yaml
volumes:
  - ./config:/app/config
```

### 4. Wrong container port

Problem: The application listens on one port, but Docker exposes or maps another port.

Solution: Ensure the application port and Docker configuration match.

dockerfile

```dockerfile
EXPOSE 8080
```

yaml

```yaml
ports:
  - "8080:8080"
```

Also ensure the application listens on:

properties

```properties
server.address=0.0.0.0
server.port=8080
```

### 5. DNS or network configuration issues

Problem: Containers cannot communicate because they are on different networks or service names cannot be resolved.

Solution: Put services on the same Docker network.

yaml

```yaml
services:
  app:
    networks:
      - app-network

  mysql-db:
    networks:
      - app-network

networks:
  app-network:
```

Use the service name for communication.

### 6. File-system permission problems

Problem: The application cannot read, write, or execute files inside the container.

Solution: Check ownership and permissions.

bash

```bash
docker exec -it <container> ls -la /app
```

Set appropriate permissions in the Dockerfile:

dockerfile

```dockerfile
RUN chown -R appuser:appuser /app
USER appuser
```

Avoid unnecessarily using `chmod 777`.

### 7. Java version mismatch

Problem: The application is compiled using one Java version but runs with another version inside Docker.

Solution: Use a compatible JDK/JRE version.

For example:

dockerfile

```dockerfile
FROM eclipse-temurin:17-jdk

WORKDIR /app

COPY target/app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Verify Java inside the container:

bash

```bash
docker exec -it <container> java -version
```

Ensure the build and runtime Java versions are compatible.

### 8. Insufficient container memory

Problem: The application crashes because the container does not have enough memory.

Solution: Check resource usage:

bash

```bash
docker stats
```

Configure memory limits appropriately:

yaml

```yaml
services:
  app:
    mem_limit: 1g
```

For Java applications, configure JVM memory:

dockerfile

```dockerfile
ENTRYPOINT ["java", "-Xms256m", "-Xmx512m", "-jar", "app.jar"]
```

Keep JVM memory below the container's total memory limit, leaving room for non-heap memory.

## Quick troubleshooting reference

| Problem | Solution |
| --- | --- |
| Localhost issue | Use container service name |
| Environment variables | Configure `environment` or `.env` |
| Missing config | Check `COPY` and volume mounts |
| Wrong port | Verify application port and port mapping |
| DNS/network | Configure shared Docker network |
| Permissions | Fix ownership and file permissions |
| Java mismatch | Use compatible Java versions |
| Memory issue | Increase memory and tune JVM heap |

## Final verification commands

After applying fixes, run:

bash

```bash
# Rebuild image
docker compose build --no-cache

# Start containers
docker compose up -d

# Check running containers
docker ps

# Check application logs
docker compose logs -f app

# Check resource usage
docker stats

# Inspect container configuration
docker inspect <container_name>
```

Interview tip: The most important thing is to remember that a Docker container is an isolated environment. Never assume that configurations, dependencies, network settings, or files available on your local machine are automatically available inside the container.

---
When a Kubernetes pod keeps restarting, I investigate the reason for the restart by checking pod status, events, container logs, resource usage, probes, and configuration.

I follow a step-by-step troubleshooting approach.

## 1. Check pod status

First, identify the pod and its current status.

bash

```bash
kubectl get pods -n <namespace>
```

Check whether the pod is showing:

- `CrashLoopBackOff` – Container repeatedly crashes.
- `Error` – Container exits with an error.
- `OOMKilled` – Container exceeded its memory limit.
- `ContainerCreating` – Container is having startup issues.

## 2. Describe the pod

This is one of the most important debugging steps.

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Check:

- Events
- Restart count
- Container state
- Last termination reason
- Liveness and readiness probe failures
- Resource limits

The Events section often provides useful clues about the root cause.

## 3. Check container logs

Check the current container logs:

bash

```bash
kubectl logs <pod-name> -n <namespace>
```

If the container has already restarted, check its previous logs:

bash

```bash
kubectl logs <pod-name> --previous -n <namespace>
```

For multiple containers:

bash

```bash
kubectl logs <pod-name> -c <container-name> --previous
```

Look for:

- Application exceptions
- Database connection failures
- Missing configuration
- Port conflicts
- Application startup failures

## 4. Check OOMKilled (Memory Issues)

Sometimes the pod restarts because it exceeds its memory limit.

Check:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

If you see:

text

```text
Reason: OOMKilled
Exit Code: 137
```

It indicates that the container was terminated due to memory pressure.

Solution: Increase the memory limit if justified and investigate memory usage.

Example:

yaml

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "1Gi"
```

Also investigate possible memory leaks.

## 5. Check Liveness and Readiness Probes

Incorrect health checks can cause Kubernetes to restart a healthy or slow-starting application.

Example:

yaml

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

Solution:

- Verify the health endpoint.
- Check the correct application port.
- Increase initial delays or failure thresholds when startup takes longer.
- Use a startup probe for slow-starting applications.

Remember:

- Liveness probe failure can restart the container.
- Readiness probe failure removes the pod from service traffic but does not restart it.

## 6. Check environment variables and ConfigMaps

Missing or incorrect environment variables can cause application startup failures.

Check:

bash

```bash
kubectl get configmap -n <namespace>
kubectl get secrets -n <namespace>
```

Inspect pod configuration:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Solution: Verify that the correct ConfigMaps, Secrets, and environment variables are referenced.

Avoid exposing secret values in logs or terminal output.

## 7. Check resource requests and limits

Incorrect CPU or memory configuration can affect application stability.

Check:

bash

```bash
kubectl top pod <pod-name> -n <namespace>
```

Check node resources:

bash

```bash
kubectl top nodes
```

Solution: Adjust resource requests and limits based on actual application requirements.

## 8. Check application dependencies

The application may be restarting because it cannot connect to:

- Database
- Redis
- External APIs
- Message queues
- Other microservices

Solution:

- Verify service names and DNS.
- Check network policies.
- Verify credentials and connection strings.
- Confirm dependent services are healthy.
- Implement appropriate retry and timeout mechanisms.

## 9. Check deployment configuration

Inspect the deployment:

bash

```bash
kubectl get deployment -n <namespace>
```

Check its configuration:

bash

```bash
kubectl describe deployment <deployment-name> -n <namespace>
```

Review:

- Container image
- Image version
- Command and arguments
- Environment variables
- Resource limits
- Volume mounts

## 10. Check node health

Sometimes the issue is related to the Kubernetes worker node.

bash

```bash
kubectl get nodes
```

Describe the affected node:

bash

```bash
kubectl describe node <node-name>
```

Look for:

- MemoryPressure
- DiskPressure
- PIDPressure
- NodeNotReady

## Quick troubleshooting summary

| Problem | Solution |
| --- | --- |
| CrashLoopBackOff | Check previous container logs |
| OOMKilled | Investigate memory and increase limits if needed |
| Liveness probe failure | Fix health endpoint or probe settings |
| Missing configuration | Verify ConfigMaps and Secrets |
| Database connection failure | Check service DNS and credentials |
| Image or startup issue | Verify image, command and entrypoint |
| CPU throttling | Review CPU requests and limits |
| Node issues | Check node conditions and events |

## Important Kubernetes troubleshooting commands

bash

```bash
# 1. Check pods
kubectl get pods -A

# 2. Describe pod
kubectl describe pod <pod-name>

# 3. Check current logs
kubectl logs <pod-name>

# 4. Check previous container logs
kubectl logs <pod-name> --previous

# 5. Check pod events
kubectl get events --sort-by=.metadata.creationTimestamp

# 6. Check resource utilization
kubectl top pods

# 7. Check node status
kubectl get nodes

# 8. Check deployment
kubectl describe deployment <deployment-name>
```

## Interview-ready answer

"If a Kubernetes pod keeps restarting, I first check its status using `kubectl get pods`. If it shows CrashLoopBackOff, I use `kubectl describe pod` to investigate events and the last termination reason.

Next, I check the previous container logs using `kubectl logs --previous` because the current container may have already restarted.

Then I investigate common causes such as application exceptions, OOMKilled errors, incorrect liveness probes, missing environment variables, ConfigMap or Secret issues, and database connectivity.

I also check resource utilization using `kubectl top pods` and verify node health.

After identifying the root cause, I fix the configuration or application issue, redeploy, and monitor the pod to confirm that its restart count remains stable."

Interview tipRemember these three commands first:

1. `kubectl get pods` – Identify the problem.
2. `kubectl describe pod` – Find the reason.
3. `kubectl logs --previous` – Find the application error.

These three commands are usually the best starting point when troubleshooting a restarting Kubernetes pod.

You can check all these details using the Kubernetes `kubectl describe pod` command. It provides most of the information in one place.

Let's go through each item with commands and examples.

## 1\. Check Events

Command:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

At the bottom, look for the Events section.

Example:

text

```text
Events:
  Type Reason Age From
  ---- ------ --- ----
  Warning BackOff 2m kubelet
  Normal Pulled 5m kubelet
  Warning Unhealthy 3m kubelet
```

Common events:

| Event | Meaning |
| --- | --- |
| BackOff | Container repeatedly failing |
| Unhealthy | Health probe failed |
| Failed | Operation failed |
| Killing | Container is being terminated |
| OOMKilling | Container killed due to memory pressure |
| FailedScheduling | Pod cannot be scheduled |

To see recent events:

bash

```bash
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## 2\. Check Restart Count

Command:

bash

```bash
kubectl get pods -n <namespace>
```

Example:

text

```text
NAME READY STATUS RESTARTS
my-app-pod 0/1 CrashLoopBackOff 8
```

Here, `RESTARTS = 8` means the container has restarted eight times.

For detailed information:

bash

```bash
kubectl get pod <pod-name> -n <namespace> \
-o jsonpath='{.status.containerStatuses[*].restartCount}'
```

## 3\. Check Container State

Command:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for:

text

```text
Containers:
  app:
    State: Waiting
      Reason: CrashLoopBackOff
    Last State: Terminated
      Reason: Error
      Exit Code: 1
    Ready: False
    Restart Count: 8
```

Container states:

- Running: Container is running.
- Waiting: Container is waiting to start.
- Terminated: Container has stopped.

You can also check using:

bash

```bash
kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[*].state}'
```

## 4\. Check Last Termination Reason

This is particularly useful when a pod keeps restarting.

Command:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for:

text

```text
Last State: Terminated
  Reason: OOMKilled
  Exit Code: 137
```

Common termination reasons:

| Reason | Meaning |
| --- | --- |
| OOMKilled | Container exceeded memory limit |
| Error | Application exited with an error |
| Completed | Application exited successfully |
| ContainerCannotRun | Container failed to start |

To check previous container logs:

bash

```bash
kubectl logs <pod-name> --previous -n <namespace>
```

This helps identify why the previous container terminated.

## 5\. Check Liveness and Readiness Probe Failures

Command:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for probe-related events:

text

```text
Warning Unhealthy 2m kubelet
Liveness probe failed:
HTTP probe failed with statuscode: 500
```

Check the configured probes:

bash

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml
```

Example configuration:

yaml

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

What to investigate:

- Is the health endpoint working?
- Is the application listening on the correct port?
- Is the application taking too long to start?
- Are probe timeout values appropriate?

Remember: Liveness failure can restart a container, whereas readiness failure only removes it from service traffic.

## 6\. Check Resource Limits

Command:

bash

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Look for:

text

```text
Limits:
  cpu: 500m
  memory: 512Mi

Requests:
  cpu: 250m
  memory: 256Mi
```

Check actual resource utilization:

bash

```bash
kubectl top pod <pod-name> -n <namespace>
```

Example:

text

```text
NAME CPU(cores) MEMORY(bytes)
my-app-pod 450m 490Mi
```

Here, memory usage is close to the configured 512Mi limit.

Check node resources too:

bash

```bash
kubectl top nodes
```

Solution: If the application genuinely needs more resources, adjust requests and limits after investigating usage and memory consumption.

## Quick reference: All commands in one place

| What to check | Command |
| --- | --- |
| Events | `kubectl describe pod <pod>` |
| Restart count | `kubectl get pods` |
| Container state | `kubectl describe pod <pod>` |
| Last termination reason | `kubectl describe pod <pod>` |
| Previous logs | `kubectl logs <pod> --previous` |
| Probe configuration | `kubectl get pod <pod> -o yaml` |
| Resource limits | `kubectl describe pod <pod>` |
| Actual CPU/memory | `kubectl top pod <pod>` |
| Node health | `kubectl describe node <node>` |

## Practical troubleshooting workflow

## Kubernetes pod restart investigation

1. Identify the restarting pod
   `kubectl get pods -n production`
2. Inspect details and events
   `kubectl describe pod my-app -n production`
3. Check previous application logs
   `kubectl logs my-app --previous -n production`
4. Check resource usage
   `kubectl top pod my-app -n production`
5. Identify root cause
   Investigate application errors, OOMKilled, probes, configuration and dependencies.
6. Fix and verify
   Redeploy and monitor restart count and pod health.

My interview recommendation: If an interviewer asks how you troubleshoot a restarting pod, start with `kubectl describe pod`. Explain the Events, Restart Count, State, Last State and probe configuration. Then use `kubectl logs --previous` to identify the actual application error.

This demonstrates practical Kubernetes troubleshooting experience.
In Kubernetes, Liveness, Readiness, and Startup Probes are health checks used to monitor containers and manage application availability.

They help Kubernetes determine:

- Is the application running properly?
- Is the application ready to receive traffic?
- Has the application finished starting?

Let's understand each one with practical examples.

## 1. Liveness Probe

Purpose: Checks whether the application is alive and functioning.

If the liveness probe fails repeatedly, Kubernetes restarts the container.

Example scenario:

Suppose a Java Spring Boot application becomes stuck due to a deadlock.

- The container is still running.
- But the application is not responding.
- The liveness probe detects the failure.
- Kubernetes restarts the container.

YAML example:

yaml

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

Meaning:

- `initialDelaySeconds: 30` – Wait 30 seconds before probing.
- `periodSeconds: 10` – Check every 10 seconds.
- `timeoutSeconds: 2` – Wait up to 2 seconds for a response.
- `failureThreshold: 3` – Restart after 3 consecutive failures.

Main usage: Restart unhealthy or stuck containers.

## 2. Readiness Probe

Purpose: Checks whether the application is ready to receive incoming traffic.

If the readiness probe fails, Kubernetes removes the pod from the Service's ready endpoints.

Importantly, Kubernetes does not restart the container just because readiness fails.

Example scenario:

Suppose a Spring Boot application starts successfully but takes time to establish a database connection.

- Container is running.
- Application is not ready to process requests.
- Readiness probe fails.
- Kubernetes does not send traffic to that pod.
- Once the application becomes ready, traffic is sent again.

YAML example:

yaml

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

Main usage: Control whether a pod receives application traffic.

## 3. Startup Probe

Purpose: Checks whether the application has successfully started.

It is especially useful for applications that take a long time to start.

Until the startup probe succeeds, Kubernetes does not execute the configured liveness and readiness probes.

Example scenario:

Suppose a Java application takes 90 seconds to start because it loads configurations and initializes several services.

- Container starts.
- Application takes time to initialize.
- Liveness probe might fail during startup if configured too aggressively.
- Startup probe allows sufficient startup time.
- Once startup succeeds, liveness and readiness checks begin.

YAML example:

yaml

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 18
```

Here:

18 failures × 10 seconds = approximately 180 seconds of startup allowance.

Main usage: Protect slow-starting applications from premature restarts.

## 4. Difference between all three probes

## How Kubernetes uses the probes

Startup Probe

Does the application start successfully?

Failure after threshold → Container restart

Liveness Is the application alive?

Failure → Restart container

Readiness Can it handle traffic?

Failure → Stop sending traffic

| Feature | Liveness | Readiness | Startup |
| --- | --- | --- | --- |
| Checks | Application health | Traffic readiness | Startup completion |
| Failure action | Restart container | Remove from ready endpoints | Restart after threshold |
| Main purpose | Recover stuck apps | Prevent traffic to unready apps | Allow slow startup |
| Runs during startup | After startup probe succeeds, if configured | After startup probe succeeds, if configured | Yes |

## 5. Real-time Spring Boot Kubernetes example

Suppose you deploy a Spring Boot application with Kubernetes.

You can configure all three probes in one Deployment:

yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: springboot-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: springboot-app
  template:
    metadata:
      labels:
        app: springboot-app
    spec:
      containers:
        - name: springboot-container
          image: springboot-app:latest
          ports:
            - containerPort: 8080

          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            periodSeconds: 10
            failureThreshold: 18

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3
```

Note: This example assumes Spring Boot Actuator is configured with Kubernetes liveness and readiness health groups enabled and the endpoints are accessible.

## 6. How to troubleshoot probe failures

Useful commands:

bash

```bash
# Check pod status
kubectl get pods

# Check probe failure events
kubectl describe pod <pod-name>

# Check application logs
kubectl logs <pod-name>

# Check previous container logs
kubectl logs <pod-name> --previous

# Check deployment configuration
kubectl get deployment <deployment-name> -o yaml
```

Look for events such as:

text

```text
Warning Unhealthy
Liveness probe failed: HTTP probe failed
```

Possible causes:

- Incorrect health endpoint.
- Wrong container port.
- Application startup taking longer than expected.
- Insufficient timeout.
- Application deadlock.
- Health endpoint returning HTTP 500.

## 7. Interview-ready answer

Question: What is the difference between Liveness, Readiness and Startup Probes?

Answer:

"In Kubernetes, we use three types of probes to monitor application health.

1. Liveness Probe: Checks whether the application is alive. If it fails repeatedly, Kubernetes restarts the container.
2. Readiness Probe: Checks whether the application is ready to receive traffic. If it fails, Kubernetes removes the pod from Service endpoints, but does not restart it.
3. Startup Probe: Checks whether the application has completed initialization. It is useful for slow-starting applications. Once it succeeds, liveness and readiness probes are activated.

In real-time projects, I generally use all three probes for Spring Boot applications to ensure application stability and availability."

## 8. Test your understanding

Kubernetes knowledge check

0/3 answered

1. A pod is running, but the application is not ready to receive traffic. Which probe handles this?

Liveness

Readiness

Startup

2. An application becomes stuck and stops responding. Which probe restarts it?

Readiness

Startup

Liveness

3. A Java application takes 2 minutes to start. Which probe is most useful?

Startup

Readiness

Liveness

 Submit answers

Remember this simple rule for interviews:

- Startup = Has it started?
- Liveness = Is it alive?
- Readiness = Can it receive traffic?

---

To deploy a new microservice version without downtime in Kubernetes, I use a Rolling Update deployment strategy, combined with readiness probes, multiple replicas, proper resource configuration, and backward-compatible application changes.

The goal is to deploy the new version gradually while the existing version continues serving user requests.

## 1. Understand the deployment strategy

Suppose we have:

- Current version: `v1`
- New version: `v2`
- Running replicas: 3

Instead of stopping all three old pods and starting new ones, Kubernetes gradually replaces old pods with new pods.

Rolling update process

Before deployment

3 replicas running

Pod 1

v1

Pod 2

v1

Pod 3

v1

During deployment

Pod 1

v2

Pod 2

v1

Pod 3

v1

After deployment

3 replicas running

Pod 1

v2

Pod 2

v2

Pod 3

v2

Traffic continues through the Kubernetes Service to healthy, ready pods during the update.

## 2. Configure RollingUpdate in Kubernetes

In the Deployment YAML, configure `maxSurge` and `maxUnavailable`.

yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: payment-service

  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
        - name: payment-service
          image: payment-service:v2

          ports:
            - containerPort: 8080

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3

          terminationMessagePolicy: File
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5"]

      terminationGracePeriodSeconds: 30
```

Important configurations:

| Configuration | Purpose |
| --- | --- |
| `replicas: 3` | Keeps multiple application instances |
| `maxSurge: 1` | Allows one additional pod during deployment |
| `maxUnavailable: 0` | Prevents planned reduction in available replicas during rollout |
| `readinessProbe` | Ensures new pods are ready before receiving traffic |
| `livenessProbe` | Restarts unhealthy containers |
| `preStop` | Allows time for traffic draining |
| `terminationGracePeriodSeconds` | Allows graceful shutdown |

## 3\. Use Kubernetes Service for traffic distribution

The Kubernetes Service distributes requests across ready pods.

yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  selector:
    app: payment-service

  ports:
    - port: 80
      targetPort: 8080

  type: ClusterIP
```

When a new pod becomes ready, it becomes eligible to receive traffic.

When an old pod is terminated, Kubernetes removes it from ready endpoints.

## 4\. Deploy the new version

First, build and push the new Docker image.

bash

```bash
docker build -t myrepo/payment-service:v2 .

docker push myrepo/payment-service:v2
```

Update the Kubernetes deployment:

bash

```bash
kubectl set image deployment/payment-service \
payment-service=myrepo/payment-service:v2
```

Monitor deployment progress:

bash

```bash
kubectl rollout status deployment/payment-service
```

Check pods:

bash

```bash
kubectl get pods -w
```

Check rollout history:

bash

```bash
kubectl rollout history deployment/payment-service
```

## 5\. Verify the application after deployment

After deploying the new version, I verify:

bash

```bash
kubectl get pods

kubectl get deployment

kubectl get endpoints payment-service

kubectl logs deployment/payment-service
```

I also check:

- Application health endpoints.
- HTTP response codes.
- Error rates.
- CPU and memory utilization.
- Database connectivity.
- Application response time.

If the new version causes issues, I roll back.

bash

```bash
kubectl rollout undo deployment/payment-service
```

This restores the previous Deployment revision, assuming it is still available.

## 6\. Additional techniques for zero-downtime deployment

Besides RollingUpdate, I consider these techniques depending on the application.

### A. Blue-Green Deployment

How to set up blue-green deployments with CircleCI - CircleCI

[circleci.com](<https://circleci.com/blog/how-to-set-up-blue-green-deployments-with-circleci/?utm_source=chatgpt.com>)

- Blue represents the current production version.
- Green represents the new version.
- Deploy and test Green independently.
- Switch traffic from Blue to Green.
- Keep Blue available for rollback.

Benefit: Fast rollback and controlled traffic switching.

### B. Canary Deployment

Mastering Kubernetes Live Cluster Updates: A Complete DevOps and Platform Engineering Guide | by Salwan Mohamed | Medium

[medium.com](<https://medium.com/%40salwan.mohamed/mastering-kubernetes-live-cluster-updates-a-complete-devops-and-platform-engineering-guide-80379eed6252?utm_source=chatgpt.com>)

- Deploy the new version alongside the existing version.
- Send a small percentage of traffic to the new version.
- Monitor errors and performance.
- Gradually increase traffic if everything works.
- Roll back if problems occur.

Benefit: Reduces the risk of releasing a faulty version to all users.

## 7\. Important things to consider

Even with RollingUpdate, downtime can happen if application-level requirements are ignored.

- Database compatibility: Use backward-compatible database migrations so old and new application versions can work simultaneously.
- Graceful shutdown: Allow existing requests to finish before terminating old pods.
- Session management: Store sessions externally, such as Redis, rather than relying on pod-local sessions.
- Multiple replicas: Ensure enough healthy replicas are available.
- Readiness checks: Never send traffic to a pod before it is actually ready.
- Monitoring: Watch application errors and latency during deployment.

Note: Kubernetes RollingUpdate alone does not guarantee zero downtime. Application behavior, traffic draining, database compatibility, and sufficient cluster capacity also matter.

## 8\. Interview-ready answer

"If I need to deploy a new microservice version without downtime, I generally use Kubernetes RollingUpdate strategy.

First, I maintain multiple replicas of the application so that some instances continue serving traffic while others are updated.

I configure `maxSurge: 1` and `maxUnavailable: 0` so Kubernetes creates a new pod before terminating an existing available pod.

I configure readiness and liveness probes to ensure that new pods are healthy before receiving traffic.

I also implement graceful shutdown so existing requests can complete before old pods terminate.

After deployment, I monitor pod health, application logs, response time, and error rates.

If anything goes wrong, I use `kubectl rollout undo` to roll back to the previous version.

For more critical applications, I can also use Blue-Green or Canary deployment strategies."

## 9\. Quick comparison for interviews

| Strategy | How it works | Best use |
| --- | --- | --- |
| Rolling Update | Gradually replaces old pods | Regular deployments |
| Blue-Green | Switches traffic between two environments | Fast rollback |
| Canary | Releases new version to a small traffic percentage | Risk-controlled releases |

Important interview takeawayRemember these five things:

1. Multiple replicas.
2. RollingUpdate strategy.
3. Readiness probes.
4. Graceful shutdown.
5. Rollback using `kubectl rollout undo`.

These are the key concepts to explain when an interviewer asks how you achieve zero-downtime deployments in Kubernetes.

---

The best way to prevent duplicate order creation when a client retries a request is to implement Idempotency using an Idempotency Key.

This is a common approach in payment systems, e-commerce APIs, and distributed systems.

## 1. Use an Idempotency Key

When the client sends an order creation request, it generates a unique key (usually a UUID).

Example:

http

```http
POST /api/orders
Idempotency-Key: 7f8a9b2c-1234-4567
Content-Type: application/json
```

json

```json
{
  "productId": 101,
  "quantity": 2
}
```

If the client retries because of a timeout or network failure, it sends the same idempotency key.

## 2. Store the key in the database

Create an idempotency table:

sql

```sql
CREATE TABLE idempotency_keys (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    idempotency_key VARCHAR(255) UNIQUE NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    response_body JSON,
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

The unique constraint ensures that two requests cannot independently claim the same key.

## 3. Backend processing logic

When a request arrives:

1. Extract the idempotency key.
2. Check whether the key already exists.
3. If it exists and processing is complete, return the previously stored response.
4. If it is currently processing, wait or return a suitable in-progress response.
5. If it doesn't exist, claim the key and create the order.
6. Store the response against the key.
7. Return the response to the client.

Example pseudocode:

javascript

```javascript
async function createOrder(request, idempotencyKey) {
    return await db.transaction(async (tx) => {

        const existing = await tx.idempotency.findUnique({
            where: { key: idempotencyKey }
        });

        if (existing) {
            if (existing.requestHash !== hash(request)) {
                throw new Error("Idempotency key reused with different request");
            }

            if (existing.status === "COMPLETED") {
                return existing.response;
            }

            throw new Error("Request is still processing");
        }

        // Claim the key using a unique database constraint
        await tx.idempotency.create({
            data: {
                key: idempotencyKey,
                requestHash: hash(request),
                status: "PROCESSING"
            }
        });

        const order = await tx.order.create({
            data: request
        });

        const response = { orderId: order.id };

        await tx.idempotency.update({
            where: { key: idempotencyKey },
            data: {
                status: "COMPLETED",
                response
            }
        });

        return response;
    });
}
```

This is illustrative pseudocode; production code must also handle concurrent insert conflicts and transaction failures.

## 4. Important edge cases

| Scenario | Expected behavior |
| --- | --- |
| Client retries same request | Return existing order |
| Two requests arrive simultaneously | Only one order gets created |
| Same key, different payload | Return HTTP 409 Conflict |
| Server crashes during processing | Recover safely without duplicate creation |
| Client retries after successful creation but lost response | Return the original response |

## 5. Additional protection

I would also implement:

- Database constraints: Use unique business identifiers where appropriate.
- Transactions: Ensure order creation and idempotency record completion happen atomically.
- Request fingerprinting: Hash the request payload to detect key reuse with different data.
- Expiration policy: Retain idempotency records long enough to cover the retry window.
- Payment idempotency: Use the same principle with the payment provider to prevent duplicate charges.

## 6. High-level architecture

Client

POST /orders + Idempotency-Key

API Server

Check idempotency key

Idempotency Check

Key exists

Return stored response

New key

Create order

Database Transaction

Save order + idempotency response atomically

## Interview-ready answer

"I would implement idempotency using a unique idempotency key generated by the client. Whenever a client creates an order, it sends that key in the request header. The backend checks whether the key has already been processed. If it has, the backend returns the previously stored response instead of creating another order. If it is a new key, the backend creates the order and stores the response in the same database transaction. I would enforce a unique constraint on the idempotency key to handle concurrent requests and use request hashing to prevent the same key from being reused with a different payload. This ensures that retries don't result in duplicate orders."

The key takeaway: Don't rely on the client to avoid retries. Make the server guarantee that processing the same logical request multiple times produces only one order.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 9:40 AM (1 day ago)
to me

For millions of records, I would implement database-level pagination and sorting, preferably using Cursor-Based Pagination (Keyset Pagination) instead of traditional offset-based pagination.

The main goals are:

- Avoid loading millions of records into application memory.
- Keep query performance consistent as data grows.
- Support efficient sorting and filtering.
- Prevent duplicate or missing records while navigating pages.

## 1. Offset-based vs Cursor-based pagination

There are two common approaches.

### A. Offset-based pagination

Example API:

http

```http
GET /api/orders?page=2&limit=20&sortBy=createdAt&order=DESC
```

SQL:

sql

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20 OFFSET 20;
```

Advantages:

- Easy to implement.
- Supports jumping directly to a page.
- Good for small datasets.

Disadvantages:

- Large offsets become expensive.
- Database still needs to scan or skip many rows.
- Concurrent inserts and deletes can cause inconsistent results.

For example, fetching page 100,000 means skipping approximately 2 million rows if the page size is 20.

### B. Cursor-based pagination (Recommended)

Instead of specifying a page number, the client sends the last record's sorting value.

Example:

http

```http
GET /api/orders?limit=20&cursor=20261129093000_105
```

SQL:

sql

```sql
SELECT *
FROM orders
WHERE (created_at, id) < ('2026-11-29 09:30:00', 105)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Here:

- `created_at` is the sorting column.
- `id` is a unique tie-breaker.
- The cursor represents the last record from the previous page.

Advantages:

- Efficient for large datasets.
- Avoids expensive OFFSET operations.
- More stable when new records are inserted.
- Works particularly well with indexed columns.

## 2. Create proper database indexes

Indexes are critical when working with millions of records.

For example:

sql

```sql
CREATE INDEX idx_orders_created_id
ON orders(created_at DESC, id DESC);
```

If users frequently filter by status:

sql

```sql
CREATE INDEX idx_orders_status_created_id
ON orders(status, created_at DESC, id DESC);
```

This helps the database locate matching records without scanning the entire table.

Important: Indexes should match actual query patterns. Creating too many indexes increases storage requirements and slows down writes.

## 3. Implement dynamic sorting safely

Suppose the client sends:

http

```http
GET /api/orders?sortBy=amount&order=DESC
```

Backend implementation:

javascript

```javascript
const allowedSortFields = [
    "created_at",
    "amount",
    "status"
];

const sortBy = allowedSortFields.includes(req.query.sortBy)
    ? req.query.sortBy
    : "created_at";

const order = req.query.order === "ASC" ? "ASC" : "DESC";

const query = `
    SELECT *
    FROM orders
    ORDER BY ${sortBy} ${order}, id DESC
    LIMIT $1
`;
```

Important: Never directly inject user-provided column names into SQL without validating them against an allowlist. Parameterized queries should be used for values.

For cursor pagination, the cursor condition must also match the selected sorting columns and direction.

## 4. API response structure

I would return a response like this:

json

```json
{
  "data": [
    {
      "id": 101,
      "amount": 2500,
      "status": "COMPLETED"
    }
  ],
  "pagination": {
    "limit": 20,
    "hasNextPage": true,
    "nextCursor": "20261129093000_101"
  }
}
```

This allows the frontend to request the next page without knowing the total number of records.

## 5. Additional optimizations for millions of records

| Optimization | Purpose |
| --- | --- |
| Cursor pagination | Avoid expensive OFFSET |
| Composite indexes | Speed up filtering and sorting |
| Select specific columns | Reduce data transfer |
| Database query optimization | Improve execution plans |
| Caching | Reduce repeated queries |
| Read replicas | Distribute read traffic |
| Table partitioning | Improve management of very large tables |
| Connection pooling | Efficient database connection management |

For example, instead of:

sql

```sql
SELECT *
FROM orders;
```

Prefer:

sql

```sql
SELECT id, amount, status, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

## 6. High-level architecture

Frontend

Filter, sort, next page

Backend API

Validate filters, sorting and cursor

Database Query Engine

Indexed WHERE + ORDER BY + LIMIT

Paginated Results

Records + next cursor

## 7. Important real-world considerations

There are a few things I would consider before deploying this:

1. Stable sorting: Always include a unique column such as `id` as a secondary sort field.
2. Concurrent updates: Cursor pagination reduces shifting caused by inserts, but updates to sorting columns can still move records between pages.
3. Consistent snapshots: If users need to browse an exact snapshot of the dataset, consider snapshot isolation or a snapshot/version boundary.
4. Total record count: Avoid running `COUNT(*)` on every request if the table contains millions of rows and exact counts aren't necessary.
5. Maximum page size: Enforce a reasonable limit, such as 100 records per request.

## Interview-ready answer

"If I have millions of records, I would prefer cursor-based pagination over offset-based pagination because OFFSET becomes expensive for deeper pages.

I would implement pagination at the database level using LIMIT and indexed WHERE conditions. For sorting, I would use validated sorting fields and composite indexes matching the filtering and sorting patterns.

I would also use a unique tie-breaker such as the primary key to guarantee deterministic ordering. The API would return the records along with a next cursor, allowing the frontend to fetch subsequent pages efficiently.

For additional scalability, I would consider caching, read replicas, partitioning, and query optimization based on actual database execution plans.

My goal would be to ensure that fetching the next page remains efficient even when the database contains millions or hundreds of millions of records."

One important distinction: Offset pagination is useful when users need direct page navigation (page 1, page 50, page 100). Cursor pagination is generally better for large datasets, infinite scrolling, and high-traffic APIs.

---

I would implement Redis caching in Spring Boot using Spring Cache Abstraction with Redis as the caching provider.

The main goal is to reduce database calls, improve API response time, and handle frequently accessed data efficiently.

Let's take an e-commerce application where we frequently fetch product details.

## 1. High-level architecture

Client / REST API

GET /api/products/101

Spring Boot Service

Check Redis cache

Cache HIT

Return data from Redis

Cache MISS

Fetch from database

Redis + Database

Store and retrieve cached product data

## 2. Add dependencies

For Maven, add Spring Cache and Redis dependencies:

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

## 3. Enable caching

In the main Spring Boot application:

java

```java
@SpringBootApplication
@EnableCaching
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(
            Application.class, args
        );
    }
}
```

`@EnableCaching` activates Spring's caching abstraction.

## 4. Configure Redis

In `application.yml`:

yaml

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2000ms
```

Make sure Redis is running and accessible.

## 5. Implement caching in the service layer

Suppose we have a ProductService.

java

```java
@Service
public class ProductService {

    @Autowired
    private ProductRepository productRepository;

    @Cacheable(
        value = "products",
        key = "#id"
    )
    public Product getProduct(Long id) {

        System.out.println("Fetching from DB");

        return productRepository.findById(id)
            .orElseThrow(
                () -> new RuntimeException("Product not found")
            );
    }
}
```

How does this work?

- First request: Redis doesn't contain the product, so Spring queries the database and stores the result in Redis.
- Second request: Spring retrieves the product from Redis.
- Subsequent requests: Database is not queried until the cache expires or is invalidated.

## 6. Implement cache updates and deletion

This is particularly important because cached data can become stale.

### Update product

java

```java
@CachePut(
    value = "products",
    key = "#product.id"
)
public Product updateProduct(Product product) {

    return productRepository.save(product);
}
```

`@CachePut` always executes the method and updates the cache with the returned result.

### Delete product

java

```java
@CacheEvict(
    value = "products",
    key = "#id"
)
public void deleteProduct(Long id) {

    productRepository.deleteById(id);
}
```

`@CacheEvict` removes the corresponding cached entry.

## 7. Configure TTL (Time To Live)

We shouldn't keep cached data forever.

For example, product details might be cached for 10 minutes.

java

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {

        return RedisCacheConfiguration
            .defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .disableCachingNullValues();
    }
}
```

You can also configure different TTLs for different cache regions, such as products, categories, and users.

## 8. Important caching strategies

| Strategy | How it works | Use case |
| --- | --- | --- |
| Cache Aside | Application checks cache first | Most common |
| Write Through | Update cache and database together | Frequently updated data |
| Write Behind | Update cache first, database later | Specialized high-write workloads |
| Read Through | Cache provider loads missing data | Managed cache architectures |

For most Spring Boot applications, I would start with Cache Aside.

## 9. Production-level considerations

For a real-world application, I would additionally consider:

- Cache invalidation: Evict or update Redis when database records change.
- TTL: Set expiration to prevent indefinitely stale data.
- Cache stampede: Prevent many simultaneous cache misses from triggering the same expensive database query.
- Serialization: Use a consistent JSON serializer and handle schema changes carefully.
- Redis availability: Define appropriate timeout and fallback behavior.
- Memory management: Configure Redis eviction policies.
- Monitoring: Monitor cache hit ratio, miss ratio, latency, memory usage, and evictions.
- Distributed environment: Remember that multiple Spring Boot instances can share the same Redis cache.

One important detail: `@Cacheable` uses Spring AOP proxies. Calling a cached method from another method in the same class generally bypasses the cache interceptor.

## 10. Example request flow

## First request

API request

Cache MISS

1. Client requests product 101.

2. Redis doesn't have the key.

3. Spring Boot fetches product from MySQL.

4. Result is stored in Redis for 10 minutes.

## Second request

API request

Cache HIT

1\. Client requests product 101 again.

2\. Spring retrieves the result from Redis.

3\. Database query is avoided.

## Interview-ready answer

"I would implement Redis caching in Spring Boot using Spring Cache Abstraction.

First, I would add the Spring Data Redis and Spring Cache dependencies and enable caching using `@EnableCaching`.

At the service layer, I would use `@Cacheable` to cache frequently accessed data. When a request comes in, Spring checks Redis first. If the data exists, it returns the cached result. Otherwise, it fetches the data from the database and stores it in Redis.

For updates, I would use `@CachePut` to refresh the cache, and for deletions, I would use `@CacheEvict` to remove stale entries.

I would also configure TTL, serialization, and appropriate Redis eviction policies.

In production, I would pay particular attention to cache invalidation, cache stampedes, Redis availability, and monitoring cache hit ratios."

A common follow-up interview question: What happens if two users update the same product simultaneously, or the database updates successfully but Redis fails?

I can walk through how to handle these scenarios using Redis, Spring Boot transactions, and distributed consistency patterns.

---
I would implement Redis caching in Spring Boot using Spring Cache Abstraction with Redis as the caching provider.

The main goal is to reduce database calls, improve API response time, and handle frequently accessed data efficiently.

Let's take an e-commerce application where we frequently fetch product details.

1. High-level architecture
Client / REST API

GET /api/products/101

Spring Boot Service

Check Redis cache

Cache HIT

Return data from Redis

Cache MISS

Fetch from database

Redis + Database

Store and retrieve cached product data

2. Add dependencies
For Maven, add Spring Cache and Redis dependencies:

xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
3. Enable caching
In the main Spring Boot application:

java
@SpringBootApplication
@EnableCaching
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(
            Application.class, args
        );
    }
}
@EnableCaching activates Spring's caching abstraction.

4. Configure Redis
In application.yml:

yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2000ms
Make sure Redis is running and accessible.

5. Implement caching in the service layer
Suppose we have a ProductService.

java
@Service
public class ProductService {

    @Autowired
    private ProductRepository productRepository;

    @Cacheable(
        value = "products",
        key = "#id"
    )
    public Product getProduct(Long id) {

        System.out.println("Fetching from DB");

        return productRepository.findById(id)
            .orElseThrow(
                () -> new RuntimeException("Product not found")
            );
    }
}
How does this work?

First request: Redis doesn't contain the product, so Spring queries the database and stores the result in Redis.

Second request: Spring retrieves the product from Redis.

Subsequent requests: Database is not queried until the cache expires or is invalidated.

6. Implement cache updates and deletion
This is particularly important because cached data can become stale.

Update product
java
@CachePut(
    value = "products",
    key = "#product.id"
)
public Product updateProduct(Product product) {

    return productRepository.save(product);
}
@CachePut always executes the method and updates the cache with the returned result.

Delete product
java
@CacheEvict(
    value = "products",
    key = "#id"
)
public void deleteProduct(Long id) {

    productRepository.deleteById(id);
}
@CacheEvict removes the corresponding cached entry.

7. Configure TTL (Time To Live)
We shouldn't keep cached data forever.

For example, product details might be cached for 10 minutes.

java
@Configuration
public class RedisConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {

        return RedisCacheConfiguration
            .defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .disableCachingNullValues();
    }
}
You can also configure different TTLs for different cache regions, such as products, categories, and users.

8. Important caching strategies
Strategy

How it works

Use case

Cache Aside

Application checks cache first

Most common

Write Through

Update cache and database together

Frequently updated data

Write Behind

Update cache first, database later

Specialized high-write workloads

Read Through

Cache provider loads missing data

Managed cache architectures

For most Spring Boot applications, I would start with Cache Aside.

9. Production-level considerations
For a real-world application, I would additionally consider:

Cache invalidation: Evict or update Redis when database records change.

TTL: Set expiration to prevent indefinitely stale data.

Cache stampede: Prevent many simultaneous cache misses from triggering the same expensive database query.

Serialization: Use a consistent JSON serializer and handle schema changes carefully.

Redis availability: Define appropriate timeout and fallback behavior.

Memory management: Configure Redis eviction policies.

Monitoring: Monitor cache hit ratio, miss ratio, latency, memory usage, and evictions.

Distributed environment: Remember that multiple Spring Boot instances can share the same Redis cache.

One important detail: @Cacheable uses Spring AOP proxies. Calling a cached method from another method in the same class generally bypasses the cache interceptor.

10. Example request flow
First request
API request

Cache MISS
1. Client requests product 101.

2. Redis doesn't have the key.

3. Spring Boot fetches product from MySQL.

4. Result is stored in Redis for 10 minutes.

Second request
API request

Cache HIT
1. Client requests product 101 again.

2. Spring retrieves the result from Redis.

3. Database query is avoided.

Interview-ready answer
"I would implement Redis caching in Spring Boot using Spring Cache Abstraction.

First, I would add the Spring Data Redis and Spring Cache dependencies and enable caching using @EnableCaching.

At the service layer, I would use @Cacheable to cache frequently accessed data. When a request comes in, Spring checks Redis first. If the data exists, it returns the cached result. Otherwise, it fetches the data from the database and stores it in Redis.

For updates, I would use @CachePut to refresh the cache, and for deletions, I would use @CacheEvict to remove stale entries.

I would also configure TTL, serialization, and appropriate Redis eviction policies.

In production, I would pay particular attention to cache invalidation, cache stampedes, Redis availability, and monitoring cache hit ratios."

A common follow-up interview question: What happens if two users update the same product simultaneously, or the database updates successfully but Redis fails?

I can walk through how to handle these scenarios using Redis, Spring Boot transactions, and distributed consistency patterns.

---

To prevent race conditions when two customers try to purchase the last available product, I would handle inventory deduction at the database level using atomic operations and transaction management.

The most important rule is: Never rely only on checking stock in Java code. The stock validation and deduction must happen atomically in the database.

Let's understand this with an e-commerce example.

## 1. Understand the race condition

Suppose a product has only 1 item in stock.

Two customers send purchase requests simultaneously.

Initial inventory

Stock = 1

Customer A

Reads stock = 1

Customer B

Reads stock = 1

Purchase succeedsA purchases 1 item

Purchase succeedsB purchases 1 item

Problem: Two orders created for one available item.

This is called a race condition.

## 2. Solution 1: Atomic SQL update (My preferred approach)

Instead of reading stock first and then updating it, perform the stock check and deduction in a single SQL statement.

sql

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 101
AND stock >= 1;
```

Then check the number of affected rows.

- If affected rows = 1, stock was successfully reserved.
- If affected rows = 0, insufficient stock.

The database executes this update atomically, so concurrent requests cannot both decrement the same last item successfully.

### Spring Boot implementation

java

```java
@Service
public class InventoryService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Transactional
    public void purchaseProduct(Long productId) {

        String sql = """
            UPDATE products
            SET stock = stock - 1
            WHERE id = ? AND stock >= 1
        """;

        int updatedRows = jdbcTemplate.update(
            sql, productId
        );

        if (updatedRows == 0) {
            throw new RuntimeException(
                "Product out of stock"
            );
        }

        // Create order after successful stock deduction
        // Both operations participate in the transaction.
    }
}
```

This is simple, efficient, and works very well for high-concurrency inventory operations.

## 3. Solution 2: Pessimistic locking

Another approach is to lock the inventory row while processing a purchase.

In Spring Data JPA:

java

```java
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT p FROM Product p
        WHERE p.id = :id
    """)
    Optional<Product> findByIdForUpdate(
        @Param("id") Long id
    );
}
```

Service implementation:

java

```java
@Transactional
public void purchase(Long productId) {

    Product product = productRepository
        .findByIdForUpdate(productId)
        .orElseThrow();

    if (product.getStock() < 1) {
        throw new RuntimeException("Out of stock");
    }

    product.setStock(product.getStock() - 1);

    productRepository.save(product);

    // Create order here
}
```

How it works:

1. Customer A acquires a database row lock.
2. Customer B must wait.
3. Customer A deducts stock and commits.
4. Customer B acquires the lock and reads the updated stock.
5. Customer B receives an out-of-stock response.

This is useful when inventory operations involve multiple database reads and writes.

## 4\. Solution 3: Optimistic locking

You can also use optimistic locking with JPA's `@Version`.

Entity:

java

```java
@Entity
public class Product {

    @Id
    private Long id;

    private Integer stock;

    @Version
    private Long version;
}
```

When two transactions read the same product, both initially see the same version.

When one transaction updates the record, the version increments.

The second transaction attempts to update using the old version and receives an optimistic locking exception.

java

```java
@Transactional
public void purchase(Long productId) {

    Product product = productRepository
        .findById(productId)
        .orElseThrow();

    if (product.getStock() < 1) {
        throw new RuntimeException("Out of stock");
    }

    product.setStock(product.getStock() - 1);

    productRepository.save(product);
}
```

You should handle `OptimisticLockingFailureException` and retry safely where appropriate.

Optimistic locking is especially useful when conflicts are relatively rare.

## 5\. Comparison of approaches

| Approach | Mechanism | Best use case |
| --- | --- | --- |
| Atomic SQL update | Single conditional update | Simple inventory deduction |
| Pessimistic locking | Database row lock | High contention |
| Optimistic locking | Version checking | Low contention |
| Redis distributed lock | Distributed coordination | Specialized distributed workflows |

My preference for ordinary inventory deduction would be the atomic SQL update because it is straightforward and avoids unnecessary locking logic in the application.

## 6\. What about creating the order and deducting stock?

This is extremely important.

Imagine:

1. Stock is successfully deducted.
2. Order creation fails.
3. Customer doesn't receive an order, but inventory is reduced.

To prevent this, I would perform both operations in the same database transaction.

java

```java
@Transactional
public Order purchase(Long productId, Long customerId) {

    int updated = jdbcTemplate.update(
        """
        UPDATE products
        SET stock = stock - 1
        WHERE id = ? AND stock >= 1
        """,
        productId
    );

    if (updated == 0) {
        throw new RuntimeException("Out of stock");
    }

    Order order = new Order();
    order.setProductId(productId);
    order.setCustomerId(customerId);
    order.setStatus("CREATED");

    return orderRepository.save(order);
}
```

If order creation fails, the stock deduction is rolled back too, provided both operations use the same transactional database.

For payments, I would not keep a database transaction open while calling an external payment gateway. Instead, I would use an inventory reservation with an expiration time and a reliable payment confirmation or compensation workflow.

## 7\. Real-world architecture

Customer A / Customer B

Simultaneous purchase requests

Spring Boot Order Service

Validate request and begin transaction

Atomic inventory update

UPDATE products SET stock = stock - 1 WHERE stock \>= 1

Success

Create order and commit transaction

Failure

Rollback or return out-of-stock response

## 8\. Additional production considerations

For a high-traffic e-commerce system, I would also implement:

- Idempotency keys: Prevent duplicate orders when clients retry requests.
- Inventory reservation: Temporarily reserve stock during checkout.
- Reservation expiry: Release stock if payment is not completed within the allowed time.
- Database constraints: Ensure stock can never become negative.
- Retry handling: Retry transient transaction failures safely.
- Monitoring: Track inventory conflicts and failed purchase attempts.

For example, a database constraint:

sql

```sql
ALTER TABLE products
ADD CONSTRAINT chk_stock_nonnegative
CHECK (stock >= 0);
```

## Interview-ready answer

"If two customers try to purchase the last available product simultaneously, I would prevent overselling using database-level concurrency control.

My preferred approach is an atomic conditional SQL update:

`UPDATE products SET stock = stock - 1 WHERE id = ? AND stock >= 1`.

I would check the affected row count. If one row is updated, the purchase can proceed. If zero rows are updated, the product is out of stock.

I would execute inventory deduction and order creation inside the same database transaction so that if order creation fails, inventory is rolled back.

For more complex inventory workflows, I could use pessimistic locking with SELECT FOR UPDATE or optimistic locking using JPA's @Version.

In production, I would also combine this with idempotency keys, inventory reservations, and reservation expiration to handle retries and payment failures."

Key takeawayThe database should be the source of truth for inventory. Redis locks or Java synchronized blocks alone are not sufficient to guarantee inventory correctness across multiple application instances.


---
Pessimistic locking with `SELECT FOR UPDATE` is a database concurrency-control mechanism that prevents multiple transactions from modifying the same record simultaneously.

It is particularly useful in e-commerce applications where multiple customers might try to purchase the last available product.

Let's understand how it works in Spring Boot, Spring Data JPA, and MySQL.

## 1. How SELECT FOR UPDATE works

Suppose a product has only one item in stock.

Two customers attempt to purchase it simultaneously.

Initial inventory

Stock = 1

Transaction A

Customer A

Transaction B

Customer B

A: SELECT FOR UPDATE

Lock acquired

A locks the product row and reads stock = 1.

B: SELECT FOR UPDATE

Waiting

B waits for A to release the row lock.

A deducts stock and commits

Stock becomes 0. The lock is released.

B acquires the lock

B reads the latest committed stock = 0 and gets an out-of-stock response.

Only one purchase succeeds

## 2. SQL implementation

You can implement pessimistic locking directly using SQL:

sql

```sql
START TRANSACTION;

SELECT *
FROM products
WHERE id = 101
FOR UPDATE;

-- Check available stock

UPDATE products
SET stock = stock - 1
WHERE id = 101;

COMMIT;
```

Important points:

- `FOR UPDATE` acquires an exclusive row lock.
- Other transactions attempting conflicting locks must wait.
- The lock is released when the transaction commits or rolls back.
- The operation must execute inside a transaction.

## 3. Spring Boot implementation using JPA

This is how I would implement it in a real Spring Boot application.

Step 1: Product entity

java

```java
@Entity
@Table(name = "products")
public class Product {

    @Id
    private Long id;

    private String name;

    private Integer stock;

    private BigDecimal price;

    // Getters and setters
}
```

Step 2: Repository

Use Spring Data JPA's `@Lock`.

java

```java
@Repository
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT p
        FROM Product p
        WHERE p.id = :id
    """)
    Optional<Product> findByIdForUpdate(
        @Param("id") Long id
    );
}
```

`PESSIMISTIC_WRITE` tells Hibernate to acquire a database write lock.

For MySQL, Hibernate typically generates SQL similar to:

sql

```sql
SELECT *
FROM products
WHERE id = ?
FOR UPDATE;
```

Step 3: Service layer

java

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final ProductRepository productRepository;
    private final OrderRepository orderRepository;

    @Transactional
    public Order purchaseProduct(
            Long productId,
            Long customerId) {

        // Acquire database lock
        Product product = productRepository
            .findByIdForUpdate(productId)
            .orElseThrow(() ->
                new RuntimeException("Product not found")
            );

        // Validate inventory
        if (product.getStock() <= 0) {
            throw new RuntimeException(
                "Product out of stock"
            );
        }

        // Deduct inventory
        product.setStock(product.getStock() - 1);

        // Create order
        Order order = new Order();
        order.setProductId(productId);
        order.setCustomerId(customerId);
        order.setStatus("CREATED");

        return orderRepository.save(order);
    }
}
```

Because both inventory deduction and order creation happen inside the same transaction, a failure during order creation rolls back the inventory update as well.

## 4. What happens if the application has multiple instances?

Suppose your application is deployed across three servers:

Server 1

Spring Boot

Server 2

Spring Boot

Server 3

Spring Boot

Shared MySQL Database

Centralized row lockingAll instances coordinate through the database lock.

This is an important advantage of pessimistic locking.

Unlike Java's `synchronized`, database locks work across multiple application instances because the database manages the locks.

## 5. Pessimistic vs Optimistic locking

| Feature | Pessimistic | Optimistic |
| --- | --- | --- |
| Mechanism | Database row lock | Version checking |
| Blocking | Yes | Usually no |
| Conflict handling | Wait for lock | Detect conflict |
| Performance | Can reduce concurrency | Good with low conflicts |
| Best for | High-contention inventory | Low-contention updates |

## 6. Important production considerations

There are some things I would be careful about:

1. Keep transactions short: Don't call external APIs while holding database locks.
2. Deadlocks: Lock multiple rows in a consistent order.
3. Lock timeout: Configure appropriate lock-wait timeouts.
4. Isolation level: Understand your database's transaction isolation and locking behavior.
5. Database indexes: Ensure the query uses an appropriate index, especially on the product ID.
6. Transaction boundaries: Ensure the method is called through Spring's transactional proxy; self-invocation can bypass `@Transactional`.
7. Stock validation: Always check available stock after acquiring the lock.

## 7. Common interview follow-up questions

Q1. What happens if Transaction A crashes after acquiring the lock?

The database rolls back the uncommitted transaction and releases its locks when the connection/transaction is terminated.

Q2. Does SELECT FOR UPDATE lock the entire table?

Generally, no. It locks the matching rows, although exact locking behavior depends on the database engine, indexes, and isolation level. In MySQL InnoDB, range queries can also involve gap or next-key locks.

Q3. Can SELECT FOR UPDATE work without @Transactional?

It needs an active transaction. Otherwise, the lock may be released immediately after the statement, depending on transaction configuration.

Q4. Does synchronized provide the same guarantee?

No. `synchronized` only coordinates threads within the same JVM. It cannot coordinate multiple Spring Boot instances.

## My recommendation

For an e-commerce application:

- Use `SELECT FOR UPDATE` when multiple operations must be performed safely against the same inventory row.
- Use atomic conditional SQL updates when the operation is simply deducting stock.
- Use `@Version` when conflicts are relatively uncommon.
- Use idempotency keys to prevent duplicate orders from client retries.

The most important interview point: Pessimistic locking prevents concurrent transactions from modifying the same inventory row until the current transaction completes. This makes it particularly useful when overselling is unacceptable.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 9:59 AM (1 day ago)
to me

In Spring Boot, I would implement global exception handling using `@RestControllerAdvice` and `@ExceptionHandler`.

This allows us to handle exceptions centrally instead of writing try-catch blocks in every controller.

It also helps maintain a consistent API error response across the entire application.

## 1. High-level architecture

Client Request

Controller

ProductController / OrderController

Service Layer

Business logic and exception throwing

Global Exception Handler

@RestControllerAdvice

Standardized Error Response

HTTP status + error code + message + timestamp

## 2. Create custom exceptions

Suppose we are developing an e-commerce application.

We might encounter exceptions such as:

- Product not found.
- Insufficient inventory.
- Order not found.
- Invalid business operation.

Create a custom exception:

java

```java
public class ProductNotFoundException
        extends RuntimeException {

    public ProductNotFoundException(String message) {
        super(message);
    }
}
```

Another custom exception:

java

```java
public class InsufficientStockException
        extends RuntimeException {

    public InsufficientStockException(String message) {
        super(message);
    }
}
```

## 3. Create a standardized error response

Instead of returning different error formats from different controllers, I would create a common response DTO.

java

```java
@Data
@Builder
public class ErrorResponse {

    private LocalDateTime timestamp;

    private int status;

    private String error;

    private String message;

    private String path;
}
```

Example JSON response:

json

```json
{
  "timestamp": "2026-11-29T10:30:00",
  "status": 404,
  "error": "NOT_FOUND",
  "message": "Product not found",
  "path": "/api/products/101"
}
```

## 4. Implement Global Exception Handling

This is the most important part.

Use `@RestControllerAdvice`.

java

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Handle product not found
    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleProductNotFound(
            ProductNotFoundException ex,
            HttpServletRequest request) {

        ErrorResponse response = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(404)
            .error("NOT_FOUND")
            .message(ex.getMessage())
            .path(request.getRequestURI())
            .build();

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(response);
    }

    // Handle insufficient stock
    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<ErrorResponse> handleInsufficientStock(
            InsufficientStockException ex,
            HttpServletRequest request) {

        ErrorResponse response = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(409)
            .error("CONFLICT")
            .message(ex.getMessage())
            .path(request.getRequestURI())
            .build();

        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
    }

    // Handle generic exceptions
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(
            Exception ex,
            HttpServletRequest request) {

        ErrorResponse response = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(500)
            .error("INTERNAL_SERVER_ERROR")
            .message("Something went wrong")
            .path(request.getRequestURI())
            .build();

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(response);
    }
}
```

Now all controllers can use the same centralized exception-handling mechanism.

## 5. Handle validation exceptions

Suppose the client sends an invalid request.

Request DTO:

java

```java
@Data
public class CreateProductRequest {

    @NotBlank(message = "Product name is required")
    private String name;

    @NotNull(message = "Price is required")
    @Positive(message = "Price must be greater than zero")
    private BigDecimal price;

    @NotNull(message = "Stock is required")
    @PositiveOrZero(message = "Stock cannot be negative")
    private Integer stock;
}
```

Controller:

java

```java
@PostMapping("/products")
public ResponseEntity<?> createProduct(
        @Valid @RequestBody CreateProductRequest request) {

    return ResponseEntity.ok(
        productService.createProduct(request)
    );
}
```

When validation fails, Spring typically throws `MethodArgumentNotValidException`.

Handle it globally:

java

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> handleValidation(
        MethodArgumentNotValidException ex) {

    Map<String, String> errors = new HashMap<>();

    ex.getBindingResult()
        .getFieldErrors()
        .forEach(error ->
            errors.put(
                error.getField(),
                error.getDefaultMessage()
            )
        );

    return ResponseEntity
        .badRequest()
        .body(errors);
}
```

Example response:

json

```json
{
  "name": "Product name is required",
  "price": "Price must be greater than zero"
}
```

## 6. Handle other common exceptions

In a production application, I would also handle:

| Exception | HTTP status | Purpose |
| --- | --- | --- |
| ProductNotFoundException | 404 | Resource not found |
| InsufficientStockException | 409 | Business conflict |
| MethodArgumentNotValidException | 400 | Validation failure |
| ConstraintViolationException | 400 | Constraint validation |
| HttpMessageNotReadableException | 400 | Invalid JSON |
| AccessDeniedException | 403 | Insufficient permissions |
| AuthenticationException | 401 | Authentication failure |
| Exception | 500 | Unexpected server error |

Important: Spring Security exceptions often need to be handled through `AuthenticationEntryPoint` and `AccessDeniedHandler`, because security filters can reject requests before they reach the controller.

## 7. How exceptions flow through the application

For example, consider a customer requesting a product that doesn't exist.

java

```java
@Service
public class ProductService {

    public Product getProduct(Long id) {

        return productRepository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(
                    "Product not found with ID: " + id
                )
            );
    }
}
```

Controller:

java

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductService productService;

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {

        return productService.getProduct(id);
    }
}
```

Execution flow:

1. Client requests `/api/products/101`.
2. Controller calls ProductService.
3. Service checks the database.
4. Product doesn't exist.
5. Service throws `ProductNotFoundException`.
6. `@RestControllerAdvice` catches the exception.
7. Handler returns HTTP 404 with a standardized JSON response.

No try-catch block is required in the controller.

## 8. Production-level best practices

For a real-world Spring Boot application, I would follow these practices:

- Consistent response structure: All APIs should return a predictable error format.
- Proper HTTP status codes: Use 400, 401, 403, 404, 409 and 500 appropriately.
- Logging: Log unexpected exceptions with stack traces, but avoid exposing sensitive information.
- Correlation IDs: Include request or trace IDs to debug issues across microservices.
- Validation: Use Jakarta Bean Validation instead of manually validating every field.
- Avoid exposing internal details: Never return database errors, SQL queries, stack traces or internal implementation details to clients.
- Specific exception handlers: Handle known exceptions before the generic exception handler.

For modern Spring Boot applications, I would also consider using Spring's `ProblemDetail` API (Spring Framework 6+) to produce standardized RFC 9457-style error responses.

## 9\. Interview-ready answer

"I would implement global exception handling using `@RestControllerAdvice` and `@ExceptionHandler` in Spring Boot.

First, I would create custom business exceptions such as ProductNotFoundException and InsufficientStockException.

Then I would create a centralized GlobalExceptionHandler class annotated with `@RestControllerAdvice`.

Inside this class, I would define separate exception handlers for business exceptions, validation exceptions, and unexpected system exceptions.

I would also create a common ErrorResponse DTO containing timestamp, HTTP status, error message, and request path.

This approach avoids duplicate try-catch blocks in controllers and ensures consistent error responses across all APIs.

In production, I would additionally implement structured logging, correlation IDs, proper HTTP status codes, and avoid exposing sensitive internal exception details."

Key takeaway: Controllers should focus on handling HTTP requests, services should handle business logic, and `@RestControllerAdvice` should centralize API exception handling.

---
Below is a complete, runnable Spring Boot 3 + Java 21 + Gradle + Docker example implementing global exception handling.

We'll build an e-commerce Product API with:

- Spring Boot REST API.
- Java 21.
- Gradle build.
- Docker and Docker Compose.
- PostgreSQL database.
- JPA/Hibernate.
- Custom business exceptions.
- Centralized `@RestControllerAdvice`.
- Request validation using Jakarta Validation.
- Standardized JSON error responses.
- Proper HTTP status codes.
- Global handling for unexpected exceptions.

## 1. Project architecture

REST Client / Postman

HTTP requests

Spring Boot 3 — Java 21

Controller → Service → Repository

GlobalExceptionHandler

@RestControllerAdvice

Standardized JSON Response

Docker Compose

Spring Boot Container

PostgreSQL Container

## 2. Project folder structure

text

```text
springboot-global-exception/
│
├── src/
│ └── main/
│ ├── java/com/example/demo/
│ │ ├── DemoApplication.java
│ │ │
│ │ ├── controller/
│ │ │ └── ProductController.java
│ │ │
│ │ ├── service/
│ │ │ └── ProductService.java
│ │ │
│ │ ├── repository/
│ │ │ └── ProductRepository.java
│ │ │
│ │ ├── entity/
│ │ │ └── Product.java
│ │ │
│ │ ├── dto/
│ │ │ ├── ProductRequest.java
│ │ │ ├── ProductResponse.java
│ │ │ └── ErrorResponse.java
│ │ │
│ │ └── exception/
│ │ ├── GlobalExceptionHandler.java
│ │ ├── ProductNotFoundException.java
│ │ └── DuplicateProductException.java
│ │
│ └── resources/
│ └── application.yml
│
├── Dockerfile
├── docker-compose.yml
├── build.gradle
└── settings.gradle
```

## 3. Gradle configuration

`settings.gradle`

groovy

```groovy
rootProject.name = 'springboot-global-exception'
```

`build.gradle`

groovy

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.7'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {

    implementation 'org.springframework.boot:spring-boot-starter-web'

    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    implementation 'org.springframework.boot:spring-boot-starter-validation'

    runtimeOnly 'org.postgresql:postgresql'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

## 4. Main application class

`DemoApplication.java`

java

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            DemoApplication.class, args
        );
    }
}
```

## 5. Create Product entity

`entity/Product.java`

java

```java
package com.example.demo.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String name;

    @Column(nullable = false)
    private BigDecimal price;

    @Column(nullable = false)
    private Integer stock;

    public Product() {
    }

    public Product(String name, BigDecimal price, Integer stock) {
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public Integer getStock() {
        return stock;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
    }

    public void setStock(Integer stock) {
        this.stock = stock;
    }
}
```

## 6. Create request and response DTOs

Using Java 21 records keeps DTOs concise.

`dto/ProductRequest.java`

java

```java
package com.example.demo.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public record ProductRequest(

    @NotBlank(message = "Product name is required")
    @Size(min = 2, max = 100,
          message = "Name must be between 2 and 100 characters")
    String name,

    @NotNull(message = "Price is required")
    @DecimalMin(value = "0.01",
                message = "Price must be greater than zero")
    BigDecimal price,

    @NotNull(message = "Stock is required")
    @PositiveOrZero(message = "Stock cannot be negative")
    Integer stock

) {}
```

`dto/ProductResponse.java`

java

```java
package com.example.demo.dto;

import java.math.BigDecimal;

public record ProductResponse(
    Long id,
    String name,
    BigDecimal price,
    Integer stock
) {}
```

`dto/ErrorResponse.java`

java

```java
package com.example.demo.dto;

import java.time.Instant;
import java.util.Map;

public record ErrorResponse(
    Instant timestamp,
    int status,
    String error,
    String message,
    String path,
    Map<String, String> validationErrors
) {}
```

## 7. Create repository

`repository/ProductRepository.java`

java

```java
package com.example.demo.repository;

import com.example.demo.entity.Product;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository
        extends JpaRepository<Product, Long> {

    boolean existsByNameIgnoreCase(String name);
}
```

## 8. Create custom exceptions

`exception/ProductNotFoundException.java`

java

```java
package com.example.demo.exception;

public class ProductNotFoundException
        extends RuntimeException {

    public ProductNotFoundException(String message) {
        super(message);
    }
}
```

`exception/DuplicateProductException.java`

java

```java
package com.example.demo.exception;

public class DuplicateProductException
        extends RuntimeException {

    public DuplicateProductException(String message) {
        super(message);
    }
}
```

## 9. Implement service layer

`service/ProductService.java`

java

```java
package com.example.demo.service;

import com.example.demo.dto.ProductRequest;
import com.example.demo.dto.ProductResponse;
import com.example.demo.entity.Product;
import com.example.demo.exception.DuplicateProductException;
import com.example.demo.exception.ProductNotFoundException;
import com.example.demo.repository.ProductRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public ProductResponse createProduct(ProductRequest request) {

        if (repository.existsByNameIgnoreCase(request.name())) {
            throw new DuplicateProductException(
                "Product already exists: " + request.name()
            );
        }

        Product product = new Product(
            request.name(),
            request.price(),
            request.stock()
        );

        Product saved = repository.save(product);

        return toResponse(saved);
    }

    @Transactional(readOnly = true)
    public ProductResponse getProduct(Long id) {

        Product product = repository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(
                    "Product not found with ID: " + id
                )
            );

        return toResponse(product);
    }

    @Transactional(readOnly = true)
    public List<ProductResponse> getAllProducts() {

        return repository.findAll()
            .stream()
            .map(this::toResponse)
            .toList();
    }

    @Transactional
    public ProductResponse updateProduct(
            Long id, ProductRequest request) {

        Product product = repository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(
                    "Product not found with ID: " + id
                )
            );

        if (repository.existsByNameIgnoreCase(request.name())
                && !product.getName().equalsIgnoreCase(request.name())) {
            throw new DuplicateProductException(
                "Product already exists: " + request.name()
            );
        }

        product.setName(request.name());
        product.setPrice(request.price());
        product.setStock(request.stock());

        return toResponse(repository.save(product));
    }

    @Transactional
    public void deleteProduct(Long id) {

        Product product = repository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(
                    "Product not found with ID: " + id
                )
            );

        repository.delete(product);
    }

    private ProductResponse toResponse(Product product) {

        return new ProductResponse(
            product.getId(),
            product.getName(),
            product.getPrice(),
            product.getStock()
        );
    }
}
```

## 10. Create REST controller

`controller/ProductController.java`

java

```java
package com.example.demo.controller;

import com.example.demo.dto.ProductRequest;
import com.example.demo.dto.ProductResponse;
import com.example.demo.service.ProductService;

import jakarta.validation.Valid;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @PostMapping
    public ResponseEntity<ProductResponse> createProduct(
            @Valid @RequestBody ProductRequest request) {

        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(productService.createProduct(request));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getProduct(
            @PathVariable Long id) {

        return ResponseEntity.ok(
            productService.getProduct(id)
        );
    }

    @GetMapping
    public ResponseEntity<List<ProductResponse>> getAllProducts() {

        return ResponseEntity.ok(
            productService.getAllProducts()
        );
    }

    @PutMapping("/{id}")
    public ResponseEntity<ProductResponse> updateProduct(
            @PathVariable Long id,
            @Valid @RequestBody ProductRequest request) {

        return ResponseEntity.ok(
            productService.updateProduct(id, request)
        );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteProduct(
            @PathVariable Long id) {

        productService.deleteProduct(id);

        return ResponseEntity.noContent().build();
    }
}
```

## 11. Implement Global Exception Handler

This is the core part of the example.

`exception/GlobalExceptionHandler.java`

java

```java
package com.example.demo.exception;

import com.example.demo.dto.ErrorResponse;

import jakarta.servlet.http.HttpServletRequest;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.*;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import java.time.Instant;
import java.util.Map;
import java.util.stream.Collectors;

@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log =
        LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 404 - Product not found
    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
            ProductNotFoundException ex,
            HttpServletRequest request) {

        return buildResponse(
            HttpStatus.NOT_FOUND,
            ex.getMessage(),
            request,
            Map.of()
        );
    }

    // 409 - Duplicate product
    @ExceptionHandler(DuplicateProductException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(
            DuplicateProductException ex,
            HttpServletRequest request) {

        return buildResponse(
            HttpStatus.CONFLICT,
            ex.getMessage(),
            request,
            Map.of()
        );
    }

    // 400 - Validation errors
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {

        Map<String, String> errors =
            ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .collect(Collectors.toMap(
                    error -> error.getField(),
                    error -> error.getDefaultMessage(),
                    (first, second) -> first
                ));

        return buildResponse(
            HttpStatus.BAD_REQUEST,
            "Validation failed",
            request,
            errors
        );
    }

    // 400 - Invalid JSON
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ErrorResponse> handleInvalidJson(
            HttpMessageNotReadableException ex,
            HttpServletRequest request) {

        return buildResponse(
            HttpStatus.BAD_REQUEST,
            "Invalid request body or JSON format",
            request,
            Map.of()
        );
    }

    // 400 - Invalid path variable type
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ErrorResponse> handleTypeMismatch(
            MethodArgumentTypeMismatchException ex,
            HttpServletRequest request) {

        return buildResponse(
            HttpStatus.BAD_REQUEST,
            "Invalid value for parameter: " + ex.getName(),
            request,
            Map.of()
        );
    }

    // 409 - Database constraint violation
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> handleDataIntegrity(
            DataIntegrityViolationException ex,
            HttpServletRequest request) {

        return buildResponse(
            HttpStatus.CONFLICT,
            "The request violates a database constraint",
            request,
            Map.of()
        );
    }

    // 500 - Unexpected exceptions
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(
            Exception ex,
            HttpServletRequest request) {

        log.error(
            "Unexpected error on request: {}",
            request.getRequestURI(),
            ex
        );

        return buildResponse(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "An unexpected internal server error occurred",
            request,
            Map.of()
        );
    }

    private ResponseEntity<ErrorResponse> buildResponse(
            HttpStatus status,
            String message,
            HttpServletRequest request,
            Map<String, String> validationErrors) {

        ErrorResponse response = new ErrorResponse(
            Instant.now(),
            status.value(),
            status.getReasonPhrase(),
            message,
            request.getRequestURI(),
            validationErrors
        );

        return ResponseEntity
            .status(status)
            .body(response);
    }
}
```

Why this implementation is useful:

- All exceptions are handled in one place.
- Controllers remain clean.
- Business exceptions are mapped to meaningful HTTP statuses.
- Validation errors return field-level details.
- Unexpected errors are logged internally without exposing stack traces to clients.

## 12. Configure PostgreSQL connection

`src/main/resources/application.yml`

yaml

```yaml
server:
  port: 8080

spring:
  application:
    name: global-exception-demo

  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/productdb}
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
    driver-class-name: org.postgresql.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        format_sql: true

  jackson:
    default-property-inclusion: non_null
```

For this demonstration, Hibernate creates or updates the database schema. For production, I would use Flyway or Liquibase migrations instead of `ddl-auto: update`.

## 13. Create Dockerfile

We'll use a multi-stage Docker build.

`Dockerfile`

dockerfile

```dockerfile
# Stage 1: Build application
FROM gradle:8.14.3-jdk21 AS build

WORKDIR /app

COPY build.gradle settings.gradle ./

COPY src ./src

RUN gradle clean bootJar --no-daemon

# Stage 2: Run application
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Why multi-stage Docker?

- Gradle and build dependencies remain in the build stage.
- The final image contains only the Java runtime and application JAR.
- This reduces the runtime image size and attack surface.

## 14. Create Docker Compose

We'll run two containers:

1. Spring Boot application.
2. PostgreSQL database.

`docker-compose.yml`

yaml

```yaml
services:

  postgres:
    image: postgres:17-alpine

    container_name: product-db

    environment:
      POSTGRES_DB: productdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d productdb"]
      interval: 5s
      timeout: 5s
      retries: 10

  springboot-app:
    build:
      context: .

    container_name: springboot-global-exception

    ports:
      - "8080:8080"

    environment:
      DB_URL: jdbc:postgresql://postgres:5432/productdb
      DB_USERNAME: postgres
      DB_PASSWORD: postgres

    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
```

Notice that the Spring Boot container connects to PostgreSQL using the hostname `postgres`, not `localhost`.

Docker Compose provides service-name-based networking.

## 15. Run the application using Docker

From the project root directory, execute:

Build and start containers

bash

```bash
docker compose up --build -d
```

Check running containers

bash

```bash
docker compose ps
```

View Spring Boot logs

bash

```bash
docker compose logs -f springboot-app
```

View PostgreSQL logs

bash

```bash
docker compose logs -f postgres
```

Stop containers

bash

```bash
docker compose down
```

To remove the database volume as well (this deletes persisted database data):

bash

```bash
docker compose down -v
```

Expected resultSpring Boot

Running

[http://localhost:8080](<http://localhost:8080?utm_source=chatgpt.com>)

PostgreSQL

Healthy

localhost:5432

---
16. Test APIs using Postman or curl
Once the containers are running, test the following endpoints.

Test 1: Create product successfully
http
POST http://localhost:8080/api/products
Content-Type: application/json
Request:

json
{
  "name": "Laptop",
  "price": 55000,
  "stock": 10
}
Expected response:

201 Created
json
{
  "id": 1,
  "name": "Laptop",
  "price": 55000,
  "stock": 10
}
Test 2: Get product
http
GET http://localhost:8080/api/products/1
200 OK
json
{
  "id": 1,
  "name": "Laptop",
  "price": 55000,
  "stock": 10
}
Test 3: Product not found
http
GET http://localhost:8080/api/products/999
404 Not Found
json
{
  "timestamp": "2026-11-29T04:30:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Product not found with ID: 999",
  "path": "/api/products/999",
  "validationErrors": {}
}
Test 4: Duplicate product
Send the same product name again:

http
POST http://localhost:8080/api/products
Content-Type: application/json
json
{
  "name": "Laptop",
  "price": 60000,
  "stock": 5
}
409 Conflict
json
{
  "status": 409,
  "error": "Conflict",
  "message": "Product already exists: Laptop"
}
Test 5: Validation failure
http
POST http://localhost:8080/api/products
Content-Type: application/json
json
{
  "name": "",
  "price": -100,
  "stock": -5
}
400 Bad Request
json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/products",
  "validationErrors": {
    "name": "Product name is required",
    "price": "Price must be greater than zero",
    "stock": "Stock cannot be negative"
  }
}
Test 6: Delete product
http
DELETE http://localhost:8080/api/products/1
204 No Content
If the product doesn't exist, the global exception handler returns 404.

17. Important production improvements
The example is suitable as a starting point. Before using it in production, I would make a few improvements.

Area

Production recommendation

Database schema

Flyway or Liquibase

Duplicate records

Database unique constraints

Logging

Structured logging with correlation IDs

Error responses

Spring ProblemDetail / RFC 9457

Security exceptions

AuthenticationEntryPoint and AccessDeniedHandler

Validation

Handle both request-body and method-level validation

Monitoring

Spring Boot Actuator

Testing

JUnit 5, Mockito, Testcontainers

One important concurrency issue: The existsByNameIgnoreCase() check alone cannot prevent two simultaneous requests from creating the same product. The database must enforce uniqueness too. For case-insensitive uniqueness in PostgreSQL, consider a unique index:

sql
CREATE UNIQUE INDEX uk_products_name_lower
ON products (LOWER(name));
The resulting database constraint violation can be handled centrally as a 409 Conflict.

Also, use environment variables or Docker secrets for database credentials rather than hardcoding passwords in production.

18. Recommended execution flow
Client sends request

POST /api/products

Controller validates request

@Valid @RequestBody

Service executes business logic

Creates product or throws a custom exception.

Repository communicates with PostgreSQL

JPA handles persistence.

Global exception handler processes failures

@RestControllerAdvice maps exceptions to HTTP responses.

Client receives standardized response

Consistent JSON structure and HTTP status.

19. Quick reference: Commands
bash
# Start application and database
docker compose up --build -d

# Check containers
docker compose ps

# View application logs
docker compose logs -f springboot-app

# Stop containers
docker compose down

# Rebuild application
docker compose up --build -d

# Remove containers and database data
docker compose down -v
My recommendation: Understand this implementation end to end, especially the difference between custom business exceptions, validation exceptions, database exceptions, and unexpected exceptions. These are frequently discussed in Spring Boot backend interviews.

The next useful step would be adding JUnit 5 + Mockito + Testcontainers integration tests to verify that all six API scenarios work correctly, including when running PostgreSQL inside Docker.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 10:18 AM (1 day ago)
to me

For this scenario, I would implement the Aggregator Pattern with Parallel API Calls using CompletableFuture or Spring WebClient.

Instead of calling Customer, Order, Payment, and Notification services sequentially, the Dashboard Service calls all four services concurrently and combines their responses into a single dashboard response.

This significantly reduces overall response time.

# 1. Understand the problem

Suppose each downstream service takes approximately 500 ms to respond.

### Sequential API calls

Sequential execution1. Customer Service — 500 ms
2. Order Service — 500 ms
3. Payment Service — 500 ms
4. Notification Service — 500 ms

Total response time

# 2000 ms

### Parallel API calls

All services are called simultaneously.

Parallel executionAll requests start at approximately the same time.

Customer Service

500 ms

Order Service

500 ms

Payment Service

500 ms

Notification Service

500 ms

Total response time

# \~500 ms

The approximate response time becomes:

$$
T_{parallel} \approx \max(T_1,T_2,T_3,T_4)
$$

Instead of:

$$
T_{sequential}=T_1+T_2+T_3+T_4
$$

Actual latency will also include network overhead, aggregation, and scheduling.

# 2. Recommended architecture

I would introduce a Dashboard Aggregator Service.

Frontend / Dashboard UI

Dashboard Aggregator Service

Spring Boot 3 + Java 21

Customer Service

Parallel

Order Service

Parallel

Payment Service

Parallel

Notification Service

Parallel

Combined Dashboard Response

The aggregator is responsible for:

- Calling downstream services concurrently.
- Collecting responses.
- Handling timeouts.
- Handling service failures.
- Combining responses into a single DTO.

# 3. Implementation using Spring Boot and Java 21

I would use Spring WebClient for non-blocking HTTP communication.

## Step 1: Add dependencies

In `build.gradle`:

groovy

```groovy
dependencies {

    implementation 'org.springframework.boot:spring-boot-starter-web'

    implementation 'org.springframework.boot:spring-boot-starter-webflux'

    implementation 'org.springframework.boot:spring-boot-starter-actuator'

}
```

You can use WebClient without converting your entire Spring MVC application to WebFlux.

## Step 2: Configure WebClient

Create `WebClientConfig.java`.

java

```java
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient customerClient(
            WebClient.Builder builder) {

        return builder
            .baseUrl("http://customer-service:8081")
            .build();
    }

    @Bean
    public WebClient orderClient(
            WebClient.Builder builder) {

        return builder
            .baseUrl("http://order-service:8082")
            .build();
    }

    @Bean
    public WebClient paymentClient(
            WebClient.Builder builder) {

        return builder
            .baseUrl("http://payment-service:8083")
            .build();
    }

    @Bean
    public WebClient notificationClient(
            WebClient.Builder builder) {

        return builder
            .baseUrl("http://notification-service:8084")
            .build();
    }
}
```

In production, I would externalize these URLs through application configuration or service discovery.

## Step 3: Create response DTOs

Customer DTO:

java

```java
public record CustomerDTO(
    Long id,
    String name,
    String email
) {}
```

Order DTO:

java

```java
public record OrderDTO(
    Long orderId,
    String status,
    BigDecimal amount
) {}
```

Payment DTO:

java

```java
public record PaymentDTO(
    Long paymentId,
    String status,
    BigDecimal amount
) {}
```

Notification DTO:

java

```java
public record NotificationDTO(
    Long id,
    String message,
    boolean read
) {}
```

Dashboard response:

java

```java
public record DashboardResponse(
    CustomerDTO customer,
    List<OrderDTO> orders,
    List<PaymentDTO> payments,
    List<NotificationDTO> notifications
) {}
```

## Step 4: Implement parallel API calls

This is the most important part.

Create `DashboardService.java`.

java

```java
@Service
public class DashboardService {

    private final WebClient customerClient;
    private final WebClient orderClient;
    private final WebClient paymentClient;
    private final WebClient notificationClient;

    public DashboardService(
            WebClient customerClient,
            WebClient orderClient,
            WebClient paymentClient,
            WebClient notificationClient) {

        this.customerClient = customerClient;
        this.orderClient = orderClient;
        this.paymentClient = paymentClient;
        this.notificationClient = notificationClient;
    }

    public Mono<DashboardResponse> getDashboard(Long customerId) {

        Mono<CustomerDTO> customer =
            customerClient.get()
                .uri("/api/customers/{id}", customerId)
                .retrieve()
                .bodyToMono(CustomerDTO.class);

        Mono<List<OrderDTO>> orders =
            orderClient.get()
                .uri("/api/orders/customer/{id}", customerId)
                .retrieve()
                .bodyToFlux(OrderDTO.class)
                .collectList();

        Mono<List<PaymentDTO>> payments =
            paymentClient.get()
                .uri("/api/payments/customer/{id}", customerId)
                .retrieve()
                .bodyToFlux(PaymentDTO.class)
                .collectList();

        Mono<List<NotificationDTO>> notifications =
            notificationClient.get()
                .uri("/api/notifications/customer/{id}", customerId)
                .retrieve()
                .bodyToFlux(NotificationDTO.class)
                .collectList();

        return Mono.zip(
            customer,
            orders,
            payments,
            notifications
        ).map(result -> new DashboardResponse(
            result.getT1(),
            result.getT2(),
            result.getT3(),
            result.getT4()
        ));
    }
}
```

### How does Mono.zip work?

`Mono.zip()` subscribes to all four publishers and combines their results when all complete successfully.

It doesn't wait for Customer Service to finish before starting Order Service.

This is why it is useful for parallel API aggregation.

One important detail: WebClient is lazy. The calls are initiated when the combined publisher is subscribed to, such as when Spring WebFlux writes the controller response.

## Step 5: Create Dashboard Controller

java

```java
@RestController
@RequestMapping("/api/dashboard")
public class DashboardController {

    private final DashboardService dashboardService;

    public DashboardController(
            DashboardService dashboardService) {

        this.dashboardService = dashboardService;
    }

    @GetMapping("/{customerId}")
    public Mono<DashboardResponse> getDashboard(
            @PathVariable Long customerId) {

        return dashboardService.getDashboard(customerId);
    }
}
```

Example request:

http

```http
GET /api/dashboard/101
```

Example response:

json

```json
{
  "customer": {
    "id": 101,
    "name": "John",
    "email": "john@example.com"
  },
  "orders": [
    {
      "orderId": 5001,
      "status": "COMPLETED",
      "amount": 2500
    }
  ],
  "payments": [
    {
      "paymentId": 9001,
      "status": "SUCCESS",
      "amount": 2500
    }
  ],
  "notifications": [
    {
      "id": 1,
      "message": "Your order has been delivered",
      "read": false
    }
  ]
}
```

# 4. What if one downstream service fails?

This is a very important production scenario.

Suppose:

- Customer Service succeeds.
- Order Service succeeds.
- Payment Service times out.
- Notification Service succeeds.

Should the entire dashboard fail?

Not necessarily.

For a dashboard, I would generally implement graceful degradation where noncritical services can return fallback data.

For example:

java

```java
Mono<List<PaymentDTO>> payments =
    paymentClient.get()
        .uri("/api/payments/customer/{id}", customerId)
        .retrieve()
        .bodyToFlux(PaymentDTO.class)
        .collectList()
        .timeout(Duration.ofSeconds(2))
        .onErrorReturn(List.of());
```

Similarly, notifications can return an empty list when unavailable.

However, I would not silently return empty customer information if customer identity is essential to the dashboard.

The decision depends on business requirements.

## Failure-handling strategy

| Service | Failure strategy |
| --- | --- |
| Customer | Fail dashboard |
| Orders | Return cached data or degraded response |
| Payments | Return cached data or unavailable status |
| Notifications | Return empty list |

For production, I would include a service availability indicator in the response rather than treating every failure as an empty successful result.

# 5. Add timeout configuration

Never allow downstream requests to wait indefinitely.

Example:

java

```java
Mono<CustomerDTO> customer =
    customerClient.get()
        .uri("/api/customers/{id}", customerId)
        .retrieve()
        .bodyToMono(CustomerDTO.class)
        .timeout(Duration.ofSeconds(2));
```

I would configure connection and response timeouts as well, using a configured Reactor Netty HTTP client.

A timeout should be selected based on the dashboard's overall latency budget, not arbitrarily.

# 6. Add Circuit Breaker using Resilience4j

Suppose Payment Service is continuously failing.

Without protection, the Dashboard Service continues sending requests, consuming resources and potentially increasing overall latency.

I would use Resilience4j Circuit Breaker.

Add dependency:

groovy

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-circuitbreaker-reactor-resilience4j'
```

Configure:

yaml

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

Apply a circuit breaker:

java

```java
Mono<List<PaymentDTO>> payments =
    paymentClient.get()
        .uri("/api/payments/customer/{id}", customerId)
        .retrieve()
        .bodyToFlux(PaymentDTO.class)
        .collectList()
        .transformDeferred(
            CircuitBreakerOperator.of(paymentCircuitBreaker)
        )
        .onErrorReturn(List.of());
```

The circuit breaker has three states:

CLOSEDNormal operation

Requests are allowed to reach Payment Service.OPENService failing

Requests are rejected immediately and fallback is used.HALF\_OPENRecovery testing

A limited number of requests are allowed to check whether the service has recovered.

Note: The circuit-breaker example assumes you have configured and injected a `CircuitBreaker` instance named `paymentCircuitBreaker`.

# 7. CompletableFuture vs WebClient

There are two common ways to achieve parallel execution.

| Feature | CompletableFuture | WebClient |
| --- | --- | --- |
| Programming style | Future-based | Reactive |
| Blocking | Can be avoided with async operations | Non-blocking I/O |
| Thread management | Executor-based | Reactor event loops |
| Combining results | `allOf()` | `Mono.zip()` |
| Best suited for | Existing synchronous applications | Reactive HTTP communication |

If the existing application uses Spring MVC and synchronous services, `CompletableFuture` is also a good option.

For example:

java

```java
CompletableFuture<CustomerDTO> customer =
    CompletableFuture.supplyAsync(
        () -> customerService.getCustomer(id),
        executor
    );

CompletableFuture<List<OrderDTO>> orders =
    CompletableFuture.supplyAsync(
        () -> orderService.getOrders(id),
        executor
    );

CompletableFuture<List<PaymentDTO>> payments =
    CompletableFuture.supplyAsync(
        () -> paymentService.getPayments(id),
        executor
    );

CompletableFuture<List<NotificationDTO>> notifications =
    CompletableFuture.supplyAsync(
        () -> notificationService.getNotifications(id),
        executor
    );

CompletableFuture.allOf(
    customer, orders, payments, notifications
).join();

DashboardResponse response = new DashboardResponse(
    customer.join(),
    orders.join(),
    payments.join(),
    notifications.join()
);
```

Here, `executor` should be a properly configured bounded thread pool, not an unbounded or unmanaged executor.

Unlike WebClient, these service methods are assumed to use synchronous HTTP clients or other synchronous operations.

# 8. Additional production optimizations

For a high-traffic dashboard, I would consider:

| Optimization | Benefit |
| --- | --- |
| Redis caching | Avoid repeated downstream calls |
| Connection pooling | Reuse HTTP connections |
| Timeout | Prevent indefinite waiting |
| Circuit breaker | Protect failing services |
| Retry | Handle transient failures |
| Bulkhead | Isolate downstream resource consumption |
| Rate limiting | Control request volume |
| API aggregation | Reduce frontend network calls |

One important point: I would not blindly retry all downstream calls. Retries should be limited to transient failures, use backoff and jitter, and respect the overall request deadline. Non-idempotent operations need additional protection.

# 9\. Interview-ready answer

"If a Dashboard Service needs information from Customer, Order, Payment, and Notification services, I would implement the Aggregator Pattern.

Instead of making sequential API calls, I would use Spring WebClient and Reactor's Mono.zip to invoke all downstream services concurrently.

Once all the required responses arrive, I would combine them into a single DashboardResponse DTO.

For production, I would implement timeouts, circuit breakers using Resilience4j, fallback responses, connection pooling, and Redis caching.

If a noncritical service fails, I would use graceful degradation rather than failing the entire dashboard.

I would also monitor downstream latency and failure rates to identify bottlenecks.

This approach reduces overall response time, improves resource utilization, and makes the dashboard more resilient to individual service failures."

## 10\. Important interview follow-up questions

1. What is the difference between `CompletableFuture.allOf()` and `Mono.zip()`?
2. How do you handle one service failing while the other three succeed?
3. What happens if all four services are slow?
4. How would you prevent thread pool exhaustion?
5. How would you implement caching for dashboard responses?
6. How do Circuit Breaker, Retry, and Bulkhead work together?
7. When would you use Kafka instead of synchronous API calls?

My recommendation: For a modern Spring Boot microservices dashboard, learn `WebClient + Mono.zip + Resilience4j` particularly well. This combination is a strong approach for concurrent downstream API orchestration.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 10:21 AM (1 day ago)
to me

In Spring Boot microservices, handling multiple downstream API calls efficiently is mainly about parallel execution, non-blocking I/O, connection pooling, timeout management, and fault tolerance.

The best approach depends on whether downstream calls are independent or dependent on each other.

## 1. Execute independent API calls in parallel

Suppose your Order Service needs data from three microservices:

- User Service – Get user details.
- Payment Service – Get payment information.
- Inventory Service – Get product availability.

A common but inefficient approach is sequential API calls.

Sequential executionjava

```java
User user = userClient.getUser(userId);
Payment payment = paymentClient.getPayment(orderId);
Inventory inventory = inventoryClient.getInventory(productId);
```

If each API takes 500 ms, total execution time is approximately 1.5 seconds.

Instead, execute calls concurrently using `CompletableFuture`.

Parallel executionjava

```java
@Service
public class OrderService {

    private final UserClient userClient;
    private final PaymentClient paymentClient;
    private final InventoryClient inventoryClient;

    private final Executor executor;

    public OrderService(
            UserClient userClient,
            PaymentClient paymentClient,
            InventoryClient inventoryClient,
            Executor executor) {
        this.userClient = userClient;
        this.paymentClient = paymentClient;
        this.inventoryClient = inventoryClient;
        this.executor = executor;
    }

    public OrderResponse getOrderDetails(
            Long userId, Long orderId, Long productId) {

        CompletableFuture<User> userFuture =
            CompletableFuture.supplyAsync(
                () -> userClient.getUser(userId), executor);

        CompletableFuture<Payment> paymentFuture =
            CompletableFuture.supplyAsync(
                () -> paymentClient.getPayment(orderId), executor);

        CompletableFuture<Inventory> inventoryFuture =
            CompletableFuture.supplyAsync(
                () -> inventoryClient.getInventory(productId), executor);

        CompletableFuture.allOf(
            userFuture, paymentFuture, inventoryFuture
        ).join();

        return new OrderResponse(
            userFuture.join(),
            paymentFuture.join(),
            inventoryFuture.join()
        );
    }
}
```

If all three calls take 500 ms, total execution time can be approximately 500 ms instead of 1.5 seconds, excluding overhead.

## 2. Configure a custom Thread Pool

Don't use the default `ForkJoinPool.commonPool()` blindly in production.

Create a dedicated executor:

java

```java
@Configuration
public class AsyncConfig {

    @Bean
    public Executor downstreamExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(20);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("downstream-");

        executor.initialize();

        return executor;
    }
}
```

Benefits:

- Controls concurrent downstream requests.
- Prevents excessive thread creation.
- Isolates downstream workloads.
- Helps avoid resource exhaustion.

Pool sizes should be tuned based on traffic, latency, and downstream capacity.

## 3. Use WebClient for Non-blocking API Calls

For high-throughput microservices, Spring WebClient is a good choice.

Unlike traditional blocking RestTemplate calls, WebClient supports non-blocking I/O.

Example:

java

```java
@Service
public class OrderService {

    private final WebClient webClient;

    public OrderService(WebClient.Builder builder) {
        this.webClient = builder.baseUrl(
            "http://user-service"
        ).build();
    }

    public Mono<OrderResponse> getOrderDetails(Long userId) {

        Mono<User> userMono =
            webClient.get()
                .uri("/users/{id}", userId)
                .retrieve()
                .bodyToMono(User.class);

        Mono<Payment> paymentMono =
            webClient.get()
                .uri("http://payment-service/payments/{id}", userId)
                .retrieve()
                .bodyToMono(Payment.class);

        return Mono.zip(userMono, paymentMono)
            .map(tuple -> new OrderResponse(
                tuple.getT1(),
                tuple.getT2()
            ));
    }
}
```

Here, `Mono.zip()` combines independent asynchronous calls.

When to use what?

| Approach | Best use case |
| --- | --- |
| RestClient | Simple synchronous API calls |
| CompletableFuture | Parallel execution with blocking clients |
| WebClient | High concurrency and non-blocking I/O |
| Spring Cloud OpenFeign | Declarative REST communication |
| Reactor Mono.zip() | Combining multiple reactive calls |

Note: OpenFeign calls are generally blocking unless explicitly integrated with an asynchronous execution model.

## 4. Implement Timeout and Retry

A downstream service might become slow or unavailable.

Never allow your service to wait indefinitely.

For example, with Resilience4j:

java

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
@TimeLimiter(name = "paymentService")
public CompletableFuture<Payment> getPayment(Long orderId) {

    return CompletableFuture.supplyAsync(
        () -> paymentClient.getPayment(orderId)
    );
}

public CompletableFuture<Payment> paymentFallback(
        Long orderId, Throwable ex) {

    return CompletableFuture.completedFuture(
        Payment.defaultPayment()
    );
}
```

Important resilience patterns:

- Timeout: Stop waiting after a defined duration.
- Retry: Retry transient failures with exponential backoff.
- Circuit Breaker: Stop calling an unhealthy downstream service temporarily.
- Bulkhead: Isolate resources for different downstream services.
- Fallback: Return cached, default, or degraded responses when appropriate.

Avoid blindly retrying non-idempotent operations such as payment creation.

## 5. Reuse HTTP Connections

Creating a new HTTP connection for every request adds overhead.

Use connection pooling with an appropriate HTTP client.

For example, WebClient can use Reactor Netty with a connection pool:

java

```java
@Bean
public WebClient webClient() {

    ConnectionProvider provider =
        ConnectionProvider.builder("custom-pool")
            .maxConnections(100)
            .pendingAcquireMaxCount(200)
            .build();

    HttpClient httpClient =
        HttpClient.create(provider)
            .responseTimeout(Duration.ofSeconds(3));

    return WebClient.builder()
        .clientConnector(
            new ReactorClientHttpConnector(httpClient)
        )
        .build();
}
```

Tune connection limits and timeouts according to actual downstream capacity.

## 6. Avoid Unnecessary API Calls

Another important optimization is reducing the number of downstream requests.

Consider:

Instead of:

text

```text
Order Service
   |
   |---- User Service (10 calls)
   |---- Product Service (10 calls)
   |---- Inventory Service (10 calls)
```

Use bulk APIs where possible:

text

```text
Order Service
   |
   |---- User Service (1 bulk call)
   |---- Product Service (1 bulk call)
   |---- Inventory Service (1 bulk call)
```

Other techniques:

- Cache frequently accessed data using Redis.
- Use pagination for large responses.
- Avoid duplicate API calls.
- Use API aggregation where appropriate.
- Consider event-driven communication for operations that don't require an immediate response.

## 7. Recommended Architecture

Service Aggregator Pattern. In this article, we are going to talk… | by Mehmet Ozkaya | Design Microservices Architecture with Patterns & Principles | Medium

[medium.com](<https://medium.com/design-microservices-architecture-with-patterns/service-aggregator-pattern-e87561a47ac6?utm_source=chatgpt.com>)

A typical production architecture looks like this:

text

```text
             Client
                |
                v
          API Gateway
                |
                v
          Order Service
                |
       +--------+--------+
       | | |
       v v v
    User Payment Inventory
   Service Service Service
       | | |
       +--------+--------+
                |
        Aggregate Results
                |
                v
          Client Response
```

The Order Service calls independent downstream services concurrently, applies timeouts and resilience policies, and aggregates the results.

## 8. What I recommend in production

| Requirement | Recommended solution |
| --- | --- |
| Parallel API calls | CompletableFuture or Mono.zip |
| High throughput | WebClient |
| API communication | OpenFeign or WebClient |
| Connection management | Connection pooling |
| Failure handling | Resilience4j |
| Distributed caching | Redis |
| Service discovery | Eureka / Kubernetes |
| Monitoring | Micrometer + Prometheus + Grafana |
| Distributed tracing | OpenTelemetry |

## 9. Interview perspective: Most important question

Interviewer: Suppose your Spring Boot service calls five downstream APIs. Four APIs respond in 200 ms, but one API takes 5 seconds. How would you optimize the overall response time?

Answer:

1. Execute independent API calls in parallel rather than sequentially.
2. Configure individual connection and response timeouts.
3. Use WebClient for non-blocking communication.
4. Apply Resilience4j Circuit Breaker and Bulkhead patterns.
5. Use caching for frequently accessed data.
6. If one API is optional, don't block the entire response unnecessarily; return a partial response or fallback.
7. Monitor latency using distributed tracing.

One important architectural principle: Your overall response time should ideally depend on the slowest required downstream API, not the sum of all downstream API response times.

If you're preparing for a senior Java/Spring Boot microservices interview, I can also walk you through a real-world implementation of an API Aggregator using WebClient, CompletableFuture, Resilience4j, and parallel downstream calls, including production-ready code.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 10:47 AM (1 day ago)
to me

# Q35. Your Spring Boot application suddenly starts returning HTTP 503. How do you investigate?

HTTP 503 – Service Unavailable means the server is currently unable to handle the request. Usually, this happens because of resource exhaustion, service unavailability, deployment issues, or dependency failures.

In a production environment, I would investigate this systematically, starting from the infrastructure layer and moving toward the application layer.

## 1. Identify where HTTP 503 is originating

First, determine whether the 503 is coming from:

- API Gateway / Load Balancer.
- Kubernetes Ingress.
- Spring Boot application.
- Downstream microservice.

Check response headers, gateway logs, application logs, and request correlation IDs.

Example:

text

```text
Client
  |
  v
API Gateway --> 503?
  |
  v
Load Balancer --> 503?
  |
  v
Spring Boot App --> 503?
  |
  v
Downstream API --> 503?
```

This is important because a 503 from an API Gateway requires a different investigation than a 503 generated by Spring Boot itself.

## 2. Check application logs

Check the application logs around the time the issue started.

Look for:

text

```text
Connection refused
Connection timeout
Read timed out
Connection pool exhausted
RejectedExecutionException
OutOfMemoryError
Too many requests
Service unavailable
```

Example:

java

```java
try {
    return paymentClient.getPayment(orderId);
} catch (Exception ex) {
    log.error("Payment service call failed", ex);
    throw ex;
}
```

Use centralized logging tools such as:

- ELK Stack
- Splunk
- Grafana Loki
- CloudWatch

Look for patterns across multiple application instances.

## 3. Check application health

Spring Boot Actuator is very useful for production troubleshooting.

Enable health and metrics endpoints:

properties

```properties
management.endpoints.web.exposure.include=health,metrics,prometheus

management.endpoint.health.show-details=when_authorized
```

Check:

http

```http
GET /actuator/health
```

Example response:

json

```json
{
  "status": "DOWN",
  "components": {
    "db": {
      "status": "DOWN"
    },
    "diskSpace": {
      "status": "UP"
    }
  }
}
```

Here, the database is unavailable, which could explain the 503 responses.

Also check:

- JVM memory.
- CPU utilization.
- Database connection pool.
- Thread pool utilization.
- HTTP connection pool.
- Application health status.

## 4. Check database connection pool exhaustion

This is a common production issue.

Suppose your application uses HikariCP.

If all database connections are occupied, new requests may wait until a connection becomes available.

Example configuration:

yaml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000
```

Check metrics:

text

```text
hikaricp.connections.active
hikaricp.connections.idle
hikaricp.connections.pending
hikaricp.connections.max
```

Example problem:

text

```text
Active connections: 20
Idle connections: 0
Pending connections: 35
Maximum connections: 20
```

Root cause: Database connection pool exhaustion.

Possible solutions:

- Identify slow SQL queries.
- Check for connection leaks.
- Optimize transaction duration.
- Tune connection pool size based on database capacity.
- Investigate database performance.

Don't blindly increase the pool size. It can overload the database.

## 5. Check downstream microservices

In microservice architecture, one unavailable downstream service can affect multiple services.

Example:

text

```text
Order Service
     |
     +---- User Service UP
     |
     +---- Payment Service DOWN
     |
     +---- Inventory Service UP
```

If Order Service depends on Payment Service, it might return 503.

Investigate:

- Is the downstream service running?
- Is DNS resolution working?
- Is the network connection healthy?
- Are downstream APIs responding slowly?
- Is the downstream connection pool exhausted?
- Is the circuit breaker OPEN?

Check Resilience4j metrics:

text

```text
resilience4j.circuitbreaker.state
resilience4j.circuitbreaker.calls
resilience4j.retry.calls
```

Possible solution:

- Configure appropriate timeouts.
- Apply circuit breakers.
- Use retries with exponential backoff for transient failures.
- Use fallbacks for optional dependencies.
- Apply bulkheads to isolate downstream calls.

## 6. Check Kubernetes and infrastructure

If the application runs in Kubernetes, investigate pod health.

Useful commands:

bash

```bash
kubectl get pods -n production
```

Check pod details:

bash

```bash
kubectl describe pod <pod-name> -n production
```

Check logs:

bash

```bash
kubectl logs <pod-name> -n production
```

Check previous container logs:

bash

```bash
kubectl logs <pod-name> -n production --previous
```

Check service endpoints:

bash

```bash
kubectl get endpoints -n production
```

Investigate:

- Are pods restarting?
- Are pods failing readiness probes?
- Are pods getting OOMKilled?
- Are all replicas unavailable?
- Is the service pointing to healthy pods?
- Is the ingress controller healthy?

Mastering Linux Troubleshooting: A Comprehensive Guide for Real-World Issues | by SAMBATH KUMAR J | Medium

[medium.com](<https://medium.com/%40SambathKumarJ/mastering-linux-troubleshooting-a-comprehensive-guide-for-real-world-issues-b716507c1a81?utm_source=chatgpt.com>)

Important distinction:

| Probe | Purpose |
| --- | --- |
| Liveness | Determines whether the container needs restarting |
| Readiness | Determines whether the pod can receive traffic |
| Startup | Allows sufficient time for application startup |

A failed readiness probe can remove a pod from Service endpoints, resulting in 503 responses if no healthy endpoints remain.

## 7. Check JVM and thread pool exhaustion

Sometimes the application is running, but it cannot process incoming requests.

Check:

- Heap memory usage.
- Garbage collection pauses.
- CPU utilization.
- Live thread count.
- Blocked threads.
- Tomcat request threads.

For example:

properties

```properties
server:
  tomcat:
    threads:
      max: 200
      min-spare: 20
```

If all Tomcat request threads are occupied waiting for slow downstream APIs, new requests may experience delays or failures.

Possible solutions:

- Identify thread-blocking operations.
- Optimize slow downstream calls.
- Configure appropriate thread pools.
- Use non-blocking WebClient where appropriate.
- Take a thread dump for deeper analysis.

## 8. Check recent deployments and configuration changes

If the application was working previously and suddenly started returning 503, check:

- Recent deployments.
- Configuration changes.
- Database credential changes.
- Service discovery changes.
- Environment variables.
- API Gateway routing changes.
- Infrastructure scaling events.

Compare the current deployment with the last known healthy deployment.

If a recent release is responsible, consider rolling back.

## 9. Real-world troubleshooting example

Imagine the following production incident:

Production incident Order Service suddenly starts returning HTTP 503.

Monitoring shows:

HTTP 503 error rate

# 35%

Database connections active

# 100%

CPU utilization

# 45%

Pending DB connections

# 35

Investigation findings

- All HikariCP connections are occupied.
- Some database queries are taking 15 seconds.
- Request threads are waiting for database connections.
- Incoming requests are timing out.

Root cause: A slow database query caused connection pool exhaustion.

Resolution:

1. Identify and optimize the slow SQL query.
2. Check for long-running transactions.
3. Release connections promptly.
4. Tune HikariCP based on database capacity.
5. Monitor active, idle, and pending connections.
6. Verify that HTTP 503 errors return to normal.

## 10. Production troubleshooting checklist

When investigating a 503 incident, I follow this sequence:

Incident investigation

0/10 completed

[ ]Identify whether 503 originates from Gateway, Load Balancer, application, or downstream service

[ ]Check application logs and correlation IDs

[ ]Verify Spring Boot Actuator health

[ ]Check CPU, memory, JVM and garbage collection

[ ]Check database connection pool exhaustion

[ ]Check downstream service availability and latency

[ ]Check Tomcat thread pool and HTTP connection pools

[ ]Check Kubernetes pod readiness, restarts and endpoints

[ ]Review recent deployments and configuration changes

[ ]Apply mitigation and verify recovery through monitoring

## 11. Interview-ready answer

If an interviewer asks this question, you can answer:

"I would investigate HTTP 503 systematically, starting from the API Gateway and Load Balancer to determine where the error originates.

First, I would check application logs and monitoring dashboards. Then I would verify Spring Boot Actuator health, JVM metrics, CPU, memory, thread pools, and database connection pools.

Since this is a microservices architecture, I would also check downstream service availability, response times, connection timeouts, and circuit breaker states.

If the application runs on Kubernetes, I would inspect pod status, readiness probes, restarts, and service endpoints.

Finally, I would correlate the incident with recent deployments or configuration changes, identify the root cause, apply the necessary fix or rollback, and verify recovery through monitoring.

My priority would be to restore service first and then perform root cause analysis to prevent recurrence."

## 12\. Follow-up questions interviewers commonly ask

These are especially important for senior Java microservices interviews:

1. Why does Kubernetes Ingress return 503 even though all Spring Boot pods are running?
2. What is the difference between HTTP 502, 503, and 504?
3. How do you troubleshoot HikariCP connection pool exhaustion?
4. What happens when all Tomcat request threads are busy?
5. How does a Circuit Breaker prevent cascading failures?
6. How would you investigate intermittent 503 errors that disappear automatically?

My recommendation: Pay particular attention to questions 1, 3, and 4. They test practical production troubleshooting skills rather than just Spring Boot theoretical knowledge.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 10:49 AM (1 day ago)
to me

# Production Troubleshooting – Follow-up Answers (Q35)

Here are interview-ready answers to all six follow-up questions, with practical Spring Boot microservices examples.

## Q1. Why does Kubernetes Ingress return 503 even though all Spring Boot pods are running?

Answer:

A pod being in the Running state does not necessarily mean it is ready to receive traffic.

Kubernetes Ingress can return 503 when it cannot find healthy backend endpoints.

### Possible reasons

1. Readiness probe is failing.
2. Kubernetes Service selector does not match pod labels.
3. Incorrect target port configuration.
4. Application is listening on a different port.
5. All pods are marked NotReady.
6. Ingress backend configuration is incorrect.

### Troubleshooting

bash

```bash
kubectl get pods -n production
```

Check whether pods are Running and Ready.

bash

```bash
kubectl get svc -n production
```

Check Service configuration.

bash

```bash
kubectl get endpoints -n production
```

Check whether healthy pod IPs are registered.

bash

```bash
kubectl describe pod <pod-name> -n production
```

Check readiness probe failures and events.

### Example problem

yaml

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

If the health endpoint returns DOWN because the database is unavailable, the pod might not become ready.

Solution: Identify why readiness is failing, correct the underlying issue, and verify that healthy endpoints are registered.

## Q2. What is the difference between HTTP 502, 503, and 504?

Answer:

These three HTTP errors generally indicate different types of infrastructure or service communication failures.

| Status | Meaning | Typical reason |
| --- | --- | --- |
| 502 | Bad Gateway | Gateway receives an invalid response from upstream |
| 503 | Service Unavailable | Service cannot currently handle requests |
| 504 | Gateway Timeout | Upstream service doesn't respond within the gateway timeout |

### Real-world example

text

```text
          Client
             |
             v
         API Gateway
             |
             v
         Order Service
             |
             v
         Payment Service
```

- 502: Payment Service closes the connection unexpectedly or returns an invalid upstream response.
- 503: Payment Service is unavailable, or the gateway has no healthy backend instances.
- 504: Payment Service takes 30 seconds to respond, but the gateway timeout is 10 seconds.

### Interview tip

Remember:

- 502 = Invalid upstream response.
- 503 = Service unavailable.
- 504 = Upstream response timeout.

## Q3. How do you troubleshoot HikariCP connection pool exhaustion?

Answer:

HikariCP is the default JDBC connection pool in many Spring Boot applications.

Connection pool exhaustion occurs when all available database connections are occupied and new requests cannot acquire a connection.

### Step 1: Check metrics

Monitor:

text

```text
hikaricp.connections.active
hikaricp.connections.idle
hikaricp.connections.pending
hikaricp.connections.max
```

Example:

text

```text
Maximum connections = 20
Active connections = 20
Idle connections = 0
Pending connections = 30
```

This indicates connection pool exhaustion.

### Step 2: Check configuration

yaml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000
      idle-timeout: 600000
      max-lifetime: 1800000
```

### Step 3: Identify root cause

Common causes:

- Slow SQL queries.
- Long-running transactions.
- Database locks.
- Connection leaks.
- Incorrect transaction boundaries.
- Excessive concurrent requests.

### Step 4: Enable leak detection temporarily

yaml

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 20000
```

This helps identify connections held longer than the configured threshold. It does not automatically prove a leak; long-running legitimate operations can also trigger it.

### Step 5: Resolve

- Optimize SQL queries.
- Avoid unnecessary database transactions.
- Ensure connections are released.
- Investigate database locks.
- Tune pool size according to database capacity.

Important: Increasing the connection pool size without checking database capacity can make the problem worse.

## Q4. What happens when all Tomcat request threads are busy?

Answer:

Spring Boot applications using embedded Tomcat process incoming HTTP requests using a thread pool.

Suppose the maximum number of request threads is 200.

yaml

```yaml
server:
  tomcat:
    threads:
      max: 200
```

If all 200 threads are busy processing requests, new incoming requests cannot immediately be processed.

They may wait in the connection backlog or experience delays and eventually time out.

### Real-world scenario

text

```text
Incoming Requests = 500

Tomcat:
  Maximum Threads = 200
  Active Threads = 200
  Remaining = 300
```

Suppose each thread is blocked waiting for a slow downstream API.

The application becomes unresponsive even though CPU utilization might be relatively low.

### How to troubleshoot?

Check:

- Tomcat busy threads.
- Active HTTP requests.
- Thread dumps.
- Downstream API latency.
- Database connection pool.
- JVM thread count.

Take a thread dump:

bash

```bash
jstack <PID> > thread-dump.txt
```

### Solutions

1. Identify blocking operations.
2. Reduce downstream API response times.
3. Configure proper timeouts.
4. Optimize database queries.
5. Use WebClient for non-blocking communication where appropriate.
6. Tune Tomcat threads based on workload.

Interview tip: Increasing Tomcat threads is not always the solution. If downstream services are slow, increasing threads can increase resource consumption and worsen the problem.

## Q5. How does Circuit Breaker prevent cascading failures?

Answer:

A Circuit Breaker prevents an application from continuously calling an unhealthy downstream service.

Consider this architecture:

text

```text
Order Service
      |
      v
Payment Service (DOWN)
      |
      v
Repeated failures
      |
      v
Order Service resources exhausted
```

Without a Circuit Breaker, Order Service might continue making requests to Payment Service, consuming threads and connections.

### Circuit Breaker has three states

CLOSEDNormal operation

Requests are allowed to reach the downstream service.OPENFailure threshold reached

Requests are rejected immediately or handled through fallback.HALF\_OPENRecovery testing

A limited number of requests are allowed to check whether the service has recovered.

### Resilience4j example

Dependency:

xml

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Implementation:

java

```java
@Service
public class PaymentService {

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public Payment getPayment(Long orderId) {

        return paymentClient.getPayment(orderId);
    }

    public Payment paymentFallback(
            Long orderId, Throwable ex) {

        return Payment.defaultPayment();
    }
}
```

Configuration:

yaml

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

Real-world benefit: One failing microservice does not continuously consume resources in other microservices.

Important: Never use a successful-looking default payment response for a failed payment operation. Fallback behavior must preserve business correctness.

## Q6. How would you investigate intermittent 503 errors that disappear automatically?

Answer:

Intermittent 503 errors are more difficult because the application may recover before we investigate.

I would focus on timestamps, correlation IDs, metrics, and distributed tracing.

### Step 1: Identify the error pattern

Check:

- Does it happen during peak traffic?
- Does it happen only for specific APIs?
- Does it affect all application instances?
- Does it happen after deployments?
- Does it happen when downstream services are slow?

### Step 2: Check monitoring dashboards

Use Prometheus and Grafana.

Monitor:

| Metric | What it indicates |
| --- | --- |
| HTTP 5xx rate | Application failures |
| CPU usage | CPU saturation |
| Heap usage | Memory pressure |
| GC pause | JVM performance |
| Hikari active connections | DB pool usage |
| Tomcat busy threads | Thread exhaustion |
| Downstream latency | Slow dependencies |

### Step 3: Check distributed tracing

Use OpenTelemetry with Jaeger, Tempo, or another tracing backend.

Example:

text

```text
Request ID: ABC123

API Gateway 20 ms
Order Service 30 ms
User Service 50 ms
Payment Service 5000 ms
Inventory Service 80 ms
```

Here, Payment Service is taking significantly longer than the other services.

### Step 4: Investigate infrastructure events

Check:

- Kubernetes pod restarts.
- Autoscaling events.
- Readiness probe failures.
- Load balancer health checks.
- Network interruptions.
- DNS resolution problems.

### Step 5: Implement preventive measures

- Configure sensible timeouts.
- Implement Circuit Breakers.
- Use bounded thread pools.
- Tune connection pools.
- Add appropriate retry policies.
- Introduce alerting for abnormal 5xx rates.

Important: Intermittent failures should be investigated using historical metrics and traces, not just current application health.

# Quick revision: All six questions

| Question | Most important concept |
| --- | --- |
| Kubernetes returns 503 | Readiness probes and endpoints |
| Difference between 502/503/504 | Gateway and upstream failures |
| HikariCP exhaustion | Database connection pool |
| Tomcat threads busy | Thread pool exhaustion |
| Circuit Breaker | Prevent cascading failures |
| Intermittent 503 | Monitoring and distributed tracing |

## Bonus: Senior-level production scenario

Interviewer asks:

"Your Spring Boot microservice is returning 503. CPU is only 30%, memory is 50%, all pods are running, and the database is healthy. What would you investigate next?"

A strong answer:

"I would not assume that the application is healthy just because CPU and memory are normal.

I would investigate Tomcat busy threads, HTTP connection pool exhaustion, downstream API latency, connection timeouts, Kubernetes readiness status, and Circuit Breaker states.

I would also check whether threads are blocked waiting for downstream responses using thread dumps and distributed tracing.

If all pods are running but not ready, I would inspect Kubernetes Service endpoints and readiness probe failures.

My goal would be to identify the bottleneck rather than blindly increasing CPU, memory, or thread counts."

This is an important senior-level distinction: A microservice can be resource-starved at the thread or connection level even when CPU and memory utilization look perfectly normal.

---
# Q36. Database connections are exhausted. What would you do?

Interview-ready answer:

If database connections are exhausted in a Spring Boot microservice, my first priority would be to identify why connections are not being released or why requests are consuming connections for too long.

I would investigate the HikariCP connection pool, slow SQL queries, long-running transactions, connection leaks, and database capacity.

I would follow a systematic troubleshooting approach.

## 1\. Understand the problem

Spring Boot commonly uses HikariCP as its database connection pool.

Suppose we configure:

yaml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000
```

This means the application can maintain up to 20 database connections in this pool.

Imagine the following production metrics:

## HikariCP connection pool

Maximum connections

# 20

Active connections

# 20

Idle connections

# 0

Pending requests

# 35

Connection pool exhaustedNew requests are waiting for database connections.

The application might start throwing:

text

```text
HikariPool-1 - Connection is not available,
request timed out after 3000ms.
```

## 2\. Check HikariCP metrics

First, I would check connection pool metrics using Spring Boot Actuator and Micrometer.

Important metrics:

| Metric | Purpose |
| --- | --- |
| `hikaricp.connections.active` | Connections currently in use |
| `hikaricp.connections.idle` | Available connections |
| `hikaricp.connections.pending` | Threads waiting for connections |
| `hikaricp.connections.max` | Maximum pool capacity |
| `hikaricp.connections.timeout` | Connection acquisition timeouts |

These metrics help determine whether the issue is temporary traffic growth or a persistent connection leak.

## 3\. Identify the root cause

I would investigate five common causes.

### A. Connection leak

A connection is acquired but not released properly.

With Spring Data JPA and standard Spring transaction management, connections are generally managed automatically.

However, manually acquired JDBC connections must be closed.

Incorrect approach:

java

```java
public void getUsers() throws SQLException {

    Connection connection =
        dataSource.getConnection();

    Statement statement =
        connection.createStatement();

    ResultSet resultSet =
        statement.executeQuery("SELECT * FROM users");

    // Connection is never closed!
}
```

Correct approach:

java

```java
public void getUsers() throws SQLException {

    try (Connection connection =
             dataSource.getConnection();

         Statement statement =
             connection.createStatement();

         ResultSet resultSet =
             statement.executeQuery(
                 "SELECT * FROM users")) {

        while (resultSet.next()) {
            System.out.println(
                resultSet.getString("name")
            );
        }
    }
}
```

Try-with-resources automatically closes JDBC resources.

### B. Slow SQL queries

Suppose 20 requests execute database queries that each take 30 seconds.

All 20 connections remain occupied, and new requests cannot acquire connections.

Solution:

- Analyze slow queries.
- Check execution plans.
- Add appropriate indexes.
- Avoid unnecessary joins.
- Optimize database access patterns.
- Monitor database locks.

### C. Long-running transactions

Example:

java

```java
@Transactional
public void processOrder() {

    Order order = orderRepository.findById(1L)
        .orElseThrow();

    // External API call
    paymentClient.processPayment(order);

    order.setStatus("COMPLETED");

    orderRepository.save(order);
}
```

Problem: The database transaction may remain open while waiting for the external payment API.

This unnecessarily increases connection holding time.

Better approach:

java

```java
public void processOrder() {

    Order order = orderService.getOrder(1L);

    paymentClient.processPayment(order);

    orderService.updateOrderStatus(
        order.getId(), "COMPLETED"
    );
}
```

Here, database operations can execute in separate, shorter transactions.

For real payment workflows, also consider idempotency and distributed transaction consistency.

### D. Traffic spikes

Suppose the application normally receives 100 requests per second but suddenly receives 1,000 requests per second.

The database connection pool may become exhausted.

Solutions:

- Rate limiting.
- API throttling.
- Horizontal scaling with database capacity awareness.
- Caching frequently accessed data.
- Optimizing queries.
- Queue-based asynchronous processing where appropriate.

### E. Database connection limit reached

Sometimes the application pool is configured correctly, but the database itself has reached its maximum connection limit.

I would check database-side active sessions, connection limits, long-running queries, and connections from other applications.

## 4\. Enable connection leak detection

HikariCP provides leak detection.

yaml

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 20000
```

If a connection is held longer than 20 seconds, HikariCP logs a warning with the acquisition stack trace.

Example:

text

```text
Connection leak detection triggered
for connection ...
```

This helps identify the code path holding the connection.

Note: A long-running legitimate transaction can also trigger this warning.

## 5\. Tune HikariCP connection pool

After identifying the root cause, I would tune the connection pool based on actual database capacity.

Example:

yaml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 30
      minimum-idle: 10
      connection-timeout: 3000
      idle-timeout: 600000
      max-lifetime: 1800000
      leak-detection-threshold: 20000
```

Important: Increasing the pool size is not always the solution.

For example:

Suppose:

- 5 application pods.
- Each pod has 30 maximum connections.
- Total possible connections = 150.

If the database supports only 100 application connections, this configuration can overload the database.

Always calculate total connections across all application instances.

$$
\text{Total Connections} =
\text{Pods} \times \text{Pool Size}
$$

## 6\. Use caching to reduce database load

If the application repeatedly fetches the same user or product information, use Redis or Spring Cache.

Example:

java

```java
@Cacheable(value = "users", key = "#userId")
public User getUser(Long userId) {

    return userRepository.findById(userId)
        .orElseThrow();
}
```

The first request retrieves data from the database. Subsequent requests can retrieve cached data.

This reduces database queries and connection usage.

Remember to configure cache expiration and invalidation to avoid stale data.

## 7\. Production troubleshooting architecture

Effective API Optimization Techniques for Modern Applications | by Code Wiz | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/effective-api-optimization-techniques-for-modern-applications-5363bd8149ff?utm_source=chatgpt.com>)

My troubleshooting flow would look like this:

Spring Boot application

HikariCP connection pool

Active = Maximum, Idle = 0

Database connection exhaustion

Investigate

Connection leaks

Slow SQL queries

Long transactions

Traffic spikes

Fix root cause and verify recovery

## 8\. Interview-ready answer (2-minute version)

"I would first check HikariCP metrics to determine whether all connections are active and whether requests are waiting for connections.

Next, I would investigate the root cause. Common reasons include connection leaks, slow SQL queries, long-running transactions, sudden traffic spikes, and database connection limits.

I would enable connection leak detection, analyze slow queries, inspect transaction boundaries, and check database-side active sessions.

If connections are being held during external API calls, I would refactor the code to minimize transaction duration.

I would also consider Redis caching to reduce unnecessary database queries.

Finally, I would tune the HikariCP pool size based on database capacity and the number of application instances.

I would not blindly increase the pool size because that could overload the database further.

After applying the fix, I would monitor active, idle, pending, and timeout metrics to verify that the connection pool is healthy."

## 9\. Additional senior-level interview questions

| Question | Key concept |
| --- | --- |
| What is the difference between maximum-pool-size and minimum-idle? | HikariCP configuration |
| Why does increasing the connection pool sometimes reduce performance? | Database contention |
| How do you identify connection leaks? | Leak detection and thread dumps |
| What happens if 10 pods each have 50 connections? | 500 potential connections |
| How does `@Transactional` affect connection usage? | Transaction lifecycle |
| Can WebClient calls cause DB connection exhaustion? | Blocking transactions and resource management |
| How do you handle database overload during traffic spikes? | Rate limiting, caching, backpressure |

## 10\. One tricky interview question

Interviewer: Your HikariCP maximum pool size is 50. All 50 connections are active. But CPU utilization is only 20%, and the database CPU is also only 15%. What could be the problem?

Strong answer:

"I would suspect that connections are being held while threads wait for something other than database computation.

For example:

- External API calls inside database transactions.
- Long-running transactions.
- Database lock contention.
- Threads blocked on application-level synchronization.
- Network delays between application and database.

I would inspect thread dumps, transaction duration, database lock information, and distributed traces to identify where connections are being held."

Senior-level takeawayDatabase connection exhaustion is not necessarily a database performance problem. It can be an application resource-management problem.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 8:41 PM (22 hours ago)
to me

Q37. Kafka messages are published successfully, but consumers are not receiving them. What could be wrong?

If Kafka producers are publishing messages successfully but consumers are not receiving them, several issues could be responsible.

### Possible causes and solutions

1. Incorrect Topic Name: The consumer may be subscribing to a different topic than the producer is publishing to.
   - Verify the topic name on both sides.
2. Consumer Group Issues: Consumers may belong to an unexpected consumer group.
   - Check the `group.id` configuration.
   - Ensure consumers are part of the correct group.
3. Offset Issues: The consumer's offset may already be at the latest position, so it won't read older messages.
   - Check `auto.offset.reset`.
   - Use `earliest` if you need to read existing messages when no valid committed offset exists.
4. Consumer Not Running: The consumer application may have crashed or may not be polling Kafka.
   - Check application logs and consumer health.
5. Partition Assignment Issues: Partitions may not be assigned correctly to consumers.
   - Check consumer group membership and partition assignments.
6. Broker Connectivity Issues: Consumers may be unable to connect to Kafka brokers.
   - Verify `bootstrap.servers`, network connectivity, and broker availability.
7. Serialization/Deserialization Errors: The consumer may fail to deserialize messages because of a mismatch in serializers and deserializers.
   - Verify key and value deserializer configurations.
8. Messages Published to Different Partitions: The consumer might not be consuming all partitions.
   - Check partition assignments and subscription configuration.
9. ACL or Permission Issues: The consumer may lack permission to read from the topic.
   - Verify topic-level READ permissions and consumer-group permissions.
10. Message Filtering: Application-level filtering may be discarding messages.
    - Check filtering logic and conditional processing.

### How to troubleshoot

Use these commands to investigate:

1. Check topic details:

bash

```bash
kafka-topics.sh --describe \
  --topic my-topic \
  --bootstrap-server localhost:9092
```

2. Check consumer group status:

bash

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group my-group
```

3. Manually consume messages:

bash

```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic my-topic \
  --from-beginning
```

### Most common interview answer

The most common reasons are:

- Incorrect topic name.
- Incorrect consumer group configuration.
- Consumer offset positioned at the latest message.
- Consumer not polling Kafka.
- Deserialization errors.
- Partition assignment problems.

Interview tip: I would first verify the topic name, check consumer group lag, inspect committed offsets, and then check consumer logs for connectivity or deserialization errors. This helps identify whether the problem is with Kafka delivery, consumer configuration, or application-level processing.

---
# Database Partitioning with Code Example

Database partitioning is a technique used to divide a large database table into smaller, manageable pieces called partitions while keeping them logically as a single table.

It improves:

- Query performance.
- Data management.
- Maintenance operations.
- Data archival and deletion.
- Scalability for large datasets.

## 1. Types of Database Partitioning

There are four commonly used partitioning strategies.

### 1. Range Partitioning

Data is divided based on a range of values, such as dates, IDs, or salary.

Example: An orders table partitioned by year.

sql

```sql

CREATE TABLE orders (
    order_id INT,
    customer_name VARCHAR(100),
    order_date DATE,
    amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

Here:

- Orders from 2024 go into `p2024`.
- Orders from 2025 go into `p2025`.
- Orders from 2026 go into `p2026`.

### 2. List Partitioning

Data is divided based on specific values.

Example: Partitioning employees based on department.

sql

```sql

CREATE TABLE employees (
    emp_id INT,
    emp_name VARCHAR(100),
    department VARCHAR(50)
)
PARTITION BY LIST COLUMNS(department) (
    PARTITION p_it VALUES IN ('IT'),
    PARTITION p_hr VALUES IN ('HR'),
    PARTITION p_sales VALUES IN ('SALES'),
    PARTITION p_other VALUES IN ('OTHER')
);
```

### 3. Hash Partitioning

Data is distributed across partitions using a hash function.

Example:

sql

```sql

CREATE TABLE customers (
    customer_id INT,
    customer_name VARCHAR(100)
)
PARTITION BY HASH(customer_id)
PARTITIONS 4;
```

Here, the database distributes customer records across four partitions based on the hash of `customer_id`.

### 4. Composite Partitioning

It combines two partitioning strategies, such as Range + Hash.

Example: First partition orders by year and then distribute them using hash partitioning.

sql

```sql

CREATE TABLE orders (
    order_id INT,
    customer_id INT,
    order_date DATE
)
PARTITION BY RANGE (YEAR(order_date))
SUBPARTITION BY HASH(customer_id)
SUBPARTITIONS 4 (
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027)
);
```

## 2. Real-Time Example

Consider an e-commerce application with 100 million order records.

Without partitioning:

Single orders table

# 100 Million

Order records

With range partitioning by year:

Partitioned orders table

2023

## 20 million

2024

## 25 million

2025

## 30 million

2026

## 25 million

Now suppose we execute:

sql

```sql
SELECT *
FROM orders
WHERE order_date >= '2026-01-01'
AND order_date < '2027-01-01';
```

The database can use partition pruning to scan only the relevant 2026 partition instead of scanning all partitions.

## 3. Difference Between Partitioning and Sharding

| Partitioning | Sharding |
| --- | --- |
| Divides a table into smaller parts | Distributes data across multiple databases |
| Often managed within one database | Usually involves multiple database instances |
| Simplifies large-table management | Helps scale database capacity horizontally |
| Can be transparent to applications | Often requires routing logic |

## 4. Advantages and Disadvantages

| Advantages | Disadvantages |
| --- | --- |
| Faster queries when pruning applies | Requires careful design |
| Easier data archival | Poor partition keys hurt performance |
| Easier bulk deletion | Cross-partition queries can be expensive |
| Better maintenance | Additional operational complexity |

## 5. Interview Question: When would you use database partitioning?

Answer:

I would use database partitioning when a table contains millions or billions of records and query performance or maintenance becomes difficult.

For example, in an e-commerce application, I would partition the orders table based on order date.

This allows the database to access relevant partitions instead of scanning the entire table. It also makes it easier to archive or delete older order data.

Important: Partitioning does not automatically improve every query. The partition key should match common query filters, and appropriate indexes are still important.

Interview tip: Remember these four types: Range, List, Hash, and Composite. They are commonly asked in Java, Spring Boot, and database interviews.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 8:47 PM (22 hours ago)
to me

# Q38. Your service is experiencing high CPU utilization. How do you debug it?

Answer:

If my Java Spring Boot microservice experiences high CPU utilization, I follow a systematic approach to identify whether the issue is caused by application code, JVM, database calls, or infrastructure.

## 1. Check CPU utilization

First, I check whether CPU utilization is consistently high or just a temporary spike.

Linux command:

bash

```bash
top
```

Or:

bash

```bash
htop
```

Check:

- Which process is consuming the most CPU.
- Whether CPU usage is continuously high.
- Number of active threads.
- Memory utilization.

To identify the Java process:

bash

```bash
ps -ef | grep java
```

## 2. Identify the high CPU thread

Once I identify the Java process ID, I check which thread is consuming CPU.

bash

```bash
top -H -p <PID>
```

This displays CPU usage at the thread level.

Convert the thread ID into hexadecimal:

bash

```bash
printf '%x\n' <THREAD_ID>
```

## 3. Take a Thread Dump

Now I capture a thread dump to identify what the high CPU thread is doing.

bash

```bash
jstack <PID> > threaddump.txt
```

Search for the thread ID (in hexadecimal) inside the thread dump.

Look for:

- Infinite loops.
- Expensive calculations.
- Deadlocks or lock contention.
- Repeated method execution.
- Excessive synchronization.

Example problem:

java

```java
while (true) {
    // No exit condition
    processData();
}
```

This can cause continuous CPU consumption.

## 4. Check JVM performance

I use JVM monitoring tools to investigate garbage collection and thread activity.

bash

```bash
jstat -gcutil <PID> 1000
```

This displays garbage collection statistics every second.

Check:

- Frequent Full GC.
- High GC activity.
- Excessive object creation.
- Memory pressure.

## 5. Check Application Logs

I inspect application logs for:

- Repeated exceptions.
- Excessive retry mechanisms.
- Infinite retry loops.
- Frequent scheduled jobs.
- Unusually high request volume.

For example, a retry mechanism without proper backoff can consume significant CPU.

## 6. Check Database and External API Calls

I investigate whether the application is creating unnecessary work through:

- Expensive database queries.
- N+1 query problems.
- Excessive API requests.
- Unnecessary JSON serialization/deserialization.
- Repeated processing of the same data.

## 7. Check Thread Pool Configuration

In Spring Boot applications, I check:

- Executor thread pool size.
- Tomcat maximum threads.
- Kafka consumer concurrency.
- Scheduled task frequency.
- Thread pool queue size.

Incorrect thread pool configuration can cause excessive context switching and CPU consumption.

## 8. Use Profiling Tools

I use profiling tools to identify methods consuming the most CPU.

Common tools:

- Java Flight Recorder (JFR): Identifies CPU hotspots, thread activity, and GC behavior.
- VisualVM: Monitors CPU, memory, and threads.
- JProfiler: Provides detailed performance profiling.
- Async-profiler: Identifies CPU-intensive methods.

## 9. Example: Java CPU-intensive code

java

```java

@RestController
public class DemoController {

    @GetMapping("/process")
    public String process() {

        long result = 0;

        // CPU-intensive operation
        for (long i = 0; i < 1_000_000_000L; i++) {
            result += i;
        }

        return "Processing completed: " + result;
    }
}
```

Problem: Every incoming request executes one billion iterations, consuming significant CPU.

Solution:

- Optimize the algorithm.
- Avoid unnecessary calculations.
- Cache frequently computed results where appropriate.
- Control concurrent requests.
- Use asynchronous processing when it is suitable.

## 10. Real-time production debugging flow

High CPU alert

Monitoring: Prometheus / Grafana

Identify the high CPU process

top / htop

Identify the high CPU thread

top -H -p PID

Analyze thread dump and CPU profile

jstack / JFR / async-profiler

Identify root cause

Infinite loop / GC / expensive code / concurrency

Fix, deploy and monitor

Verify CPU utilization returns to normal

## Interview-ready answer

"In production, if my Spring Boot microservice experiences high CPU utilization, first I check CPU metrics using Grafana and identify the affected Java process using top.

Then I identify the high CPU thread using `top -H -p PID`, capture a thread dump using `jstack`, and analyze what that thread is executing.

I also check JVM garbage collection using `jstat`, application logs, database queries, and thread pool configurations.

If necessary, I use Java Flight Recorder or async-profiler to identify CPU-intensive methods.

Once I identify the root cause, such as an infinite loop, inefficient algorithm, excessive object creation, or unnecessary retries, I fix the code, deploy the changes, and monitor CPU utilization to confirm the issue is resolved."

## Important commands to remember

| Command | Purpose |
| --- | --- |
| `top` | Check CPU utilization |
| `top -H -p PID` | Identify high CPU threads |
| `jstack PID` | Capture thread dump |
| `jstat -gcutil PID 1000` | Monitor garbage collection |
| `jcmd PID JFR.start` | Start Java Flight Recording |
| `ps -ef \\| grep java` | Identify Java process |

Follow-up interview question: What is the difference between high CPU utilization caused by an infinite loop and high CPU utilization caused by frequent Garbage Collection?

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 8:49 PM (21 hours ago)
to me

# Q40. How would you investigate a memory leak in production without restarting the service?

Answer:

If a Java Spring Boot microservice experiences a memory leak in production, I would investigate it without restarting the service because restarting may temporarily hide the problem and cause service downtime.

My approach would be to monitor memory usage, analyze heap dumps, inspect GC behavior, and identify objects that are not being garbage collected.

## 1. Check memory utilization

First, I check the JVM memory utilization.

Linux commands:

bash

```bash
top -p <PID>
```

Check JVM memory:

bash

```bash
jcmd <PID> GC.heap_info
```

This helps identify:

- Current heap usage.
- Maximum heap size.
- Used and available memory.
- Whether memory usage is continuously increasing.

## 2. Monitor Garbage Collection

I use `jstat` to monitor garbage collection.

bash

```bash
jstat -gcutil <PID> 1000
```

Check:

- Eden space utilization.
- Old generation utilization.
- Minor GC frequency.
- Full GC frequency.
- Whether memory usage remains high after Full GC.

Important observation: If old-generation memory continuously increases even after Full GC, it could indicate a memory leak.

## 3. Take a Heap Dump Without Restarting

This is one of the most important steps.

I can capture a heap dump from the running JVM without restarting the application.

bash

```bash
jcmd <PID> GC.heap_dump /tmp/heapdump.hprof
```

Alternatively:

bash

```bash
jmap -dump:format=b,file=/tmp/heapdump.hprof <PID>
```

Important: Heap dumps can be large and may trigger a Full GC or cause a significant pause. I would assess the production impact, available disk space, and memory headroom before capturing one.

## 4. Analyze the Heap Dump

I use the following tools:

- Eclipse Memory Analyzer (MAT).
- VisualVM.
- JProfiler.
- YourKit.

In Eclipse MAT, I investigate:

- Dominator Tree.
- Leak Suspects Report.
- Retained Heap.
- Duplicate objects.
- Objects with unexpected growth.
- References preventing garbage collection.

Basic Tutorial

Bootstrap

Running Leak Suspect Report

Basic Concepts of Java Heap Dump Analysis with MAT | by Isuru Perera | Medium

Running Leak Suspect Report

10 Tips for using the Eclipse Memory Analyzer

JVM Internals: Обзор и примеры | abykov.dev

Different Ways to Capture Java Heap Dumps and find Memory Leak - Linux Tutorial and something else.....

### Example of a memory leak in Java

Consider this code:

java

```java

import java.util.*;

public class CacheService {

    private static final List<Object> cache =
            new ArrayList<>();

    public void addData(Object data) {
        // Objects are continuously added
        // but never removed
        cache.add(data);
    }
}
```

Problem:

- Objects are continuously added to the static list.
- The list holds references to those objects.
- Garbage Collector cannot remove them.
- Heap memory continuously increases.

Solution:

Use a bounded cache with an eviction policy, such as Caffeine.

java

```java

import com.github.benmanes.caffeine.cache.*;
import org.springframework.stereotype.Service;

@Service
public class CacheService {

    private final Cache<String, Object> cache =
        Caffeine.newBuilder()
            .maximumSize(1000)
            .build();

    public void addData(String key, Object value) {
        cache.put(key, value);
    }

    public Object getData(String key) {
        return cache.getIfPresent(key);
    }
}
```

This prevents unlimited cache growth.

## 5. Check Common Memory Leak Areas

In Spring Boot applications, I investigate:

| Area | Possible problem |
| --- | --- |
| Static collections | Objects retained indefinitely |
| Cache | No eviction policy |
| ThreadLocal | Values not removed |
| ExecutorService | Unbounded task queues |
| Event listeners | Unregistered listeners |
| Database connections | Connection leaks |
| Large collections | Unnecessary object retention |
| Kafka consumers | Accumulating records in memory |

## 6. Use Java Flight Recorder (JFR)

JFR helps investigate memory allocation and garbage collection behavior in a running JVM.

Start recording:

bash

```bash
jcmd <PID> JFR.start \
  name=MemoryAnalysis \
  settings=profile \
  duration=5m \
  filename=/tmp/memory.jfr
```

Analyze the recording using Java Mission Control.

It helps identify:

- Objects frequently allocated.
- Memory allocation hotspots.
- GC activity.
- Thread behavior.
- Allocation patterns over time.

## 7. Monitor Memory After Fixing the Issue

After identifying and fixing the root cause, I monitor:

- Heap utilization.
- Old generation memory.
- GC frequency.
- GC pause duration.
- Container memory usage.
- Application response time.

I also verify that memory usage stabilizes instead of continuously increasing.

## 8. Real-Time Production Debugging Flow

Memory usage continuously increasing

Prometheus / Grafana alerts

Check JVM heap and GC

jcmd / jstat

Capture heap dump

jcmd GC.heap\_dump

Analyze retained objects

Eclipse MAT / JProfiler

Identify memory leak

Static collections / Cache / ThreadLocal

Fix and monitor

Validate memory stabilization

## Interview-ready answer

"In production, if I suspect a memory leak, I would first investigate without restarting the service.

I would check JVM heap utilization using `jcmd` and monitor garbage collection using `jstat`.

If I observe that old-generation memory keeps increasing even after Full GC, I would suspect that objects are being retained unnecessarily.

Next, I would capture a heap dump from the running JVM using `jcmd GC.heap_dump` and analyze it using Eclipse MAT.

I would check the Dominator Tree and Leak Suspects Report to identify objects consuming the most retained memory.

For example, it could be an unbounded cache, static collection, ThreadLocal variable, or an unbounded executor queue.

After identifying the root cause, I would fix the application code, deploy the fix safely, and monitor heap usage and GC metrics to confirm that memory usage stabilizes."

## Important interview follow-up questions

1. What is the difference between memory leak and memory overflow (OutOfMemoryError)?
2. What is the difference between Heap Dump and Thread Dump?
3. How does Garbage Collector identify objects eligible for collection?
4. What is the difference between Shallow Heap and Retained Heap?
5. How can ThreadLocal cause memory leaks in Java?
6. Can taking a heap dump affect production performance?

Most important point: A memory leak does not always mean that Java objects are never garbage collected. It often means objects remain reachable through references even though the application no longer needs them.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Nov 29, 8:51 PM (21 hours ago)
to me

# Q40 – Memory Leak: 6 Important Java Interview Follow-up Questions with Answers

## 1. What is the difference between Memory Leak and OutOfMemoryError?

Memory Leak:

A memory leak occurs when an application keeps references to objects that are no longer required. Because these objects are still reachable, the Garbage Collector cannot remove them.

OutOfMemoryError:

An OutOfMemoryError occurs when the JVM cannot allocate the required memory because the available memory is insufficient.

Example of Memory Leak:

java

```java
public class MemoryLeakExample {

    static List<Object> list = new ArrayList<>();

    public static void main(String[] args) {

        while (true) {
            list.add(new byte[1024 * 1024]);
        }
    }
}
```

Here, objects are continuously added to a static list and never removed.

Eventually, the JVM may throw:

text

```text
java.lang.OutOfMemoryError: Java heap space
```

| Memory Leak | OutOfMemoryError |
| --- | --- |
| Objects are unnecessarily retained | JVM cannot allocate required memory |
| Usually caused by incorrect references | Can be caused by leaks or insufficient memory |
| May gradually increase memory usage | Can occur suddenly or gradually |
| Can eventually cause OOM | Is an error condition |

Interview answer: A memory leak is a possible cause of OutOfMemoryError, but every OutOfMemoryError is not necessarily caused by a memory leak.

## 2. What is the difference between Heap Dump and Thread Dump?

Both are important JVM troubleshooting tools.

Heap Dump

A snapshot of objects and their references in JVM heap memory.

Used to investigate:

- Memory leaks.
- Large object retention.
- OutOfMemoryError.
- Unnecessary object creation and retention.

Command:

bash

```bash
jcmd <PID> GC.heap_dump /tmp/heap.hprof
```

Thread Dump

A snapshot of all JVM threads and their current execution states.

Used to investigate:

- Deadlocks.
- Blocked threads.
- High CPU utilization.
- Thread contention.
- Application hangs.

Command:

bash

```bash
jstack <PID> > thread_dump.txt
```

| Heap Dump | Thread Dump |
| --- | --- |
| Shows objects in memory | Shows thread execution |
| Used for memory analysis | Used for concurrency analysis |
| Usually large file | Usually smaller file |
| Analyzed using Eclipse MAT | Analyzed using thread dump analyzers |

Interview answer: If my application has high memory usage, I take a heap dump. If my application is hanging or experiencing high CPU utilization, I take a thread dump.

## 3. How does Garbage Collector identify objects eligible for collection?

Java Garbage Collector uses reachability analysis.

It starts from GC Roots and identifies objects that are reachable.

Objects that cannot be reached from any GC Root are eligible for garbage collection.

Identifying Performance Bottlenecks | Mastering High Performance with Kotlin

[subscription.packtpub.com](<https://subscription.packtpub.com/book/programming/9781788996648/1/ch01lvl1sec02/reasons-for-performance-issues?utm_source=chatgpt.com>)

Common GC Roots include:

- Local variables and references in active thread stacks.
- Active Java threads.
- Static references.
- JNI references.
- Other JVM-managed references.

Example:

java

```java
public class GCExample {

    public static void main(String[] args) {

        Employee emp = new Employee();

        emp = null;

        System.gc();
    }
}
```

Explanation:

1. An Employee object is created.
2. The `emp` reference points to that object.
3. We assign `null` to `emp`.
4. If no other reachable reference exists, the object becomes eligible for garbage collection.

Important: Calling `System.gc()` only requests garbage collection. It does not guarantee immediate execution.

Interview answer: Garbage Collector identifies unreachable objects using reachability analysis starting from GC Roots. Objects that are no longer reachable become eligible for garbage collection.

## 4. What is the difference between Shallow Heap and Retained Heap?

This is a commonly asked Eclipse MAT interview question.

Shallow Heap:

The memory occupied by an object itself, excluding the objects it references.

Retained Heap:

The amount of memory that would become reclaimable if a particular object and the objects exclusively retained by it were removed.

Example:

java

```java
class Department {
    Employee employee;
}

class Employee {
    byte[] data = new byte[1024 * 1024];
}
```

Suppose:

- Department object occupies 24 bytes.
- Employee object occupies 16 bytes.
- Employee's byte array occupies approximately 1 MB plus its object overhead.

Memory illustration

Department

24 bytes

Employee

16 bytes

Employee byte array

\~1 MB

Illustrative sizes only; actual object sizes depend on JVM configuration.

- Department's shallow heap is approximately 24 bytes.
- Its retained heap may include the Employee and byte array if they are exclusively reachable through that Department.

Interview answer: Shallow heap represents the memory occupied by an individual object, whereas retained heap represents the memory that could be reclaimed if that object and its exclusively retained objects became unreachable.

## 5\. How can ThreadLocal cause memory leaks in Java?

ThreadLocal allows each thread to maintain its own copy of a variable.

It is commonly used in:

- Request context.
- User authentication information.
- Transaction context.
- Logging correlation IDs.

Problematic example:

java

```java
public class ThreadLocalExample {

    private static final ThreadLocal<byte[]> local =
            new ThreadLocal<>();

    public void process() {

        local.set(new byte[10 * 1024 * 1024]);

        // Processing logic
    }
}
```

Suppose a Tomcat thread pool uses the same worker threads for multiple HTTP requests.

If we don't remove ThreadLocal values:

- The thread continues to hold the value.
- The thread may remain alive for a long time.
- The associated object may remain reachable.
- Memory consumption can increase.

Correct implementation:

java

```java
public class ThreadLocalExample {

    private static final ThreadLocal<byte[]> local =
            new ThreadLocal<>();

    public void process() {

        try {
            local.set(new byte[10 * 1024 * 1024]);

            // Processing logic

        } finally {
            local.remove();
        }
    }
}
```

Why use `finally`?

Because it executes even when an exception occurs, helping ensure ThreadLocal cleanup.

Interview answer: ThreadLocal can cause memory leaks when values are stored in long-lived thread-pool threads and are not removed after processing. I use `ThreadLocal.remove()` inside a finally block to clean up the values.

## 6\. Can taking a Heap Dump affect production performance?

Yes. Taking a heap dump can affect production performance.

Possible impacts include:

1. Application pause: Heap dump generation can cause significant JVM pauses, depending on JVM and collection behavior.
2. CPU consumption: JVM needs CPU resources to generate the dump.
3. Disk space: Heap dumps can be several GB in size.
4. Memory pressure: Heap dump generation and associated operations can increase resource pressure.
5. Application latency: Requests may become slower during the operation.

### How to safely take a heap dump in production?

Before taking a heap dump:

- Check current heap utilization.
- Check available disk space.
- Assess application traffic and latency.
- Prefer a low-traffic window when possible.
- Ensure the dump is stored in a secure location.
- Be aware that heap dumps may contain sensitive application data.

Command:

bash

```bash
jcmd <PID> GC.heap_dump /tmp/heapdump.hprof
```

For a less intrusive initial investigation, consider Java Flight Recorder (JFR), which can collect allocation and GC information with relatively low overhead when configured appropriately.

Interview answer: Yes, heap dump generation can impact production performance because it may trigger GC activity, consume CPU, and cause application pauses. I would assess production impact, disk capacity, and traffic before capturing it. For initial investigation, I may use JFR to collect memory allocation information.

## Quick revision table

| Question | Key concept |
| --- | --- |
| 1\. Memory Leak vs OOM | Unnecessary retention vs allocation failure |
| 2\. Heap Dump vs Thread Dump | Memory vs thread execution |
| 3\. How GC works | Reachability analysis and GC Roots |
| 4\. Shallow vs Retained Heap | Object size vs reclaimable memory |
| 5\. ThreadLocal leak | Use `remove()` in finally |
| 6\. Heap dump impact | CPU, disk, GC and application pauses |

## Real-world production scenario

Interviewer: Your Spring Boot application is running in production. Heap memory is continuously increasing from 40% to 90%. What exactly will you do?

My answer would be:

1. Check heap utilization using Grafana and JVM metrics.
2. Monitor GC behavior using `jstat`.
3. Check whether old-generation memory increases even after Full GC.
4. Start JFR to identify allocation hotspots.
5. Capture a heap dump if production impact is acceptable.
6. Analyze the Dominator Tree and Leak Suspects Report using Eclipse MAT.
7. Identify the root cause, such as an unbounded cache or ThreadLocal leak.
8. Fix the code and deploy the change safely.
9. Monitor heap utilization and GC behavior after deployment.

My key interview recommendation: Be particularly confident explaining Heap Dump, Thread Dump, GC Roots, Retained Heap, and ThreadLocal. These concepts are frequently connected in Java production troubleshooting interviews.

---
