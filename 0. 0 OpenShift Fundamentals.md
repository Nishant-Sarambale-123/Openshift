# **OpenShift Interview Notes – 1. OpenShift Fundamentals**

These notes cover all the topics from your list in **simple English**, with definitions, explanations, practical examples, important commands, and interview questions.

The content is structured for AWS DevOps / DevOps Engineer / OpenShift Administrator interviews.

## **1. What is OpenShift?**

**OpenShift** is a Kubernetes-based container application platform developed by Red Hat. It is used to deploy, manage, scale, and monitor containerized applications.

OpenShift provides additional enterprise features on top of Kubernetes, such as:

- Automated application deployment.
- Container orchestration.
- Built-in CI/CD integration.
- Security and access management.
- Application scaling and load balancing.
- Monitoring and logging.
- Web-based management console.
- Operator-based application management.

**Example:**

Suppose we have a Java application.

1. Developer pushes code to GitHub.
2. Jenkins builds the application using Maven.
3. Docker image is created.
4. Image is pushed to a container registry.
5. OpenShift pulls the image.
6. OpenShift deploys the application inside a Pod.
7. OpenShift Service exposes the application internally.
8. Route makes the application accessible externally.

**Interview answer:**

OpenShift is an enterprise Kubernetes platform provided by Red Hat. It helps us automate container deployment, scaling, networking, security, and application management.

## **2. What is Kubernetes?**

**Kubernetes (K8s)** is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

It manages containers across multiple machines called nodes.

**Key features:**

- Container orchestration.
- Automated deployment.
- Auto-scaling.
- Self-healing.
- Load balancing.
- Service discovery.
- Rolling updates and rollbacks.
- Storage orchestration.
- Configuration and secret management.

**Example:**

Suppose an application has three replicas running inside Kubernetes.

If one Pod crashes, Kubernetes automatically creates another Pod to maintain the desired replica count.

**Important Kubernetes objects:**

| Component        | Purpose                            |
| ---------------- | ---------------------------------- |
| Pod              | Smallest deployable unit           |
| Deployment       | Manages application replicas       |
| Service          | Provides stable network access     |
| ConfigMap        | Stores application configuration   |
| Secret           | Stores sensitive information       |
| Ingress          | Manages external HTTP/HTTPS access |
| PersistentVolume | Provides persistent storage        |
| StatefulSet      | Manages stateful applications      |
| DaemonSet        | Runs Pods on selected nodes        |
| Job              | Runs tasks until completion        |
| CronJob          | Runs scheduled tasks               |

**Interview answer:**

Kubernetes is an open-source container orchestration tool that manages containerized applications. It provides features like auto-scaling, self-healing, load balancing, and automated deployments.

## **3. OpenShift vs Kubernetes**

OpenShift is built on Kubernetes but provides additional enterprise features and tools.

| Feature           | Kubernetes                       | OpenShift                                  |
| ----------------- | -------------------------------- | ------------------------------------------ |
| Platform          | Open-source orchestration        | Enterprise container platform              |
| Vendor            | CNCF ecosystem                   | Red Hat                                    |
| Installation      | Multiple installation methods    | Red Hat-supported installation methods     |
| Web Console       | Optional dashboards              | Built-in web console                       |
| CLI               | kubectl                          | oc and kubectl                             |
| Container Runtime | Supports CRI-compatible runtimes | CRI-O by default                           |
| Security          | Kubernetes security controls     | Additional security defaults and policies  |
| Networking        | CNI-based networking             | OpenShift networking integration           |
| External Access   | Ingress                          | Routes and Ingress                         |
| CI/CD             | External tools or integrations   | OpenShift Pipelines and other integrations |
| Operators         | Supported                        | Integrated OperatorHub                     |
| Image Registry    | External or self-managed         | Integrated registry capability             |

**Important interview point:**

OpenShift uses Kubernetes internally. It does not replace Kubernetes; it extends Kubernetes with additional enterprise capabilities.

## **4. OpenShift Architecture**

OpenShift follows a Kubernetes-based architecture consisting of two major node types:

1. Control Plane Nodes.
2. Worker Nodes.

[Overview of OpenShift Architecture](https://images.openai.com/static-rsc-4/xD-3OTjMMaIVkRrY6D-DuLXksZcg9d3BInvaXKDF5Bg3FPJ28xh15yixhFx9IckeISZTmZzmNd_o3fAGDCiKkyUPxs7ru7x5cUihmd7KTy1bX-u9_eSnokdVnHS_QcFeKvjckFIyfOQU_kyyKTxy8X8xTthQ_IRN0q24pHoGXMA?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/overview-openshift-architecture-ajithkumar-subramanian-ko6cc?utm_source=chatgpt.com)

### **A. Control Plane Nodes**

Control Plane Nodes manage and control the entire OpenShift cluster.

Responsibilities:

- Manage cluster configuration.
- Schedule workloads.
- Maintain cluster state.
- Handle API requests.
- Monitor cluster resources.
- Manage worker nodes.

Important components:

- API Server.
- etcd.
- Scheduler.
- Controller Manager.
- OpenShift Controllers.

### **B. Worker Nodes**

Worker Nodes are responsible for running application workloads.

They contain:

- Kubelet.
- CRI-O.
- Kube-proxy or the OpenShift networking implementation.
- Pods.
- Containers.

**Example:**

Suppose we have an OpenShift cluster with:

- 3 Control Plane Nodes.
- 3 Worker Nodes.

Control Plane Nodes manage the cluster, while Worker Nodes run applications such as Java, Python, and Node.js services.

**Interview answer:**

OpenShift architecture consists of Control Plane and Worker Nodes. Control Plane manages the cluster, and Worker Nodes execute application workloads inside Pods.

## **5. OpenShift Container Platform (OCP)**

**OCP stands for OpenShift Container Platform.**

It is Red Hat's enterprise Kubernetes platform used to build, deploy, and manage containerized applications.

OCP provides:

- Kubernetes orchestration.
- Container image management.
- Application deployment.
- Networking and routing.
- Monitoring and logging.
- Role-Based Access Control (RBAC).
- Security policies.
- Operator Lifecycle Management.
- Integrated developer and administrator consoles.

### **OpenShift deployment options**

- **Self-managed OCP:** Installed and managed on infrastructure such as VMware, bare metal, or cloud platforms.
- **ROSA:** Red Hat OpenShift Service on AWS.
- **ARO:** Azure Red Hat OpenShift.
- **OpenShift Dedicated:** Managed OpenShift service on supported cloud infrastructure.

**Interview answer:**

OCP is Red Hat's enterprise Kubernetes distribution that provides a complete platform for deploying and managing containerized applications with built-in security, networking, monitoring, and automation capabilities.

## **6. OpenShift vs OKD**

**OKD stands for Origin Community Distribution of Kubernetes.**

OKD is the community distribution of Kubernetes that serves as the upstream community project for Red Hat OpenShift.

| Feature   | OpenShift                          | OKD                                              |
| --------- | ---------------------------------- | ------------------------------------------------ |
| Type      | Enterprise platform                | Community distribution                           |
| Support   | Red Hat enterprise support         | Community support                                |
| Licensing | Subscription-based                 | Open-source                                      |
| Updates   | Red Hat release lifecycle          | Community release lifecycle                      |
| Security  | Enterprise security features       | Community-managed features                       |
| Usage     | Production enterprise environments | Learning, development and community environments |
| Support   | Official Red Hat support           | Community forums                                 |

**Important point:**

OKD is useful for learning OpenShift concepts without purchasing an enterprise subscription.

**Interview answer:**

OKD is the community distribution of Kubernetes and the upstream project for Red Hat OpenShift. OpenShift provides enterprise support, certification, and additional production-focused capabilities.

## **7. OpenShift 4.x Architecture**

OpenShift 4.x introduced a modern architecture based heavily on Kubernetes Operators.

The biggest difference between OpenShift 3.x and 4.x is the use of Operators for automated installation, configuration, upgrades, and lifecycle management.

[A Guide to Enterprise Kubernetes with OpenShift](https://images.openai.com/static-rsc-4/R5QidnJOeOXl_Zs1szRObMGIFuuOeIRwowUw3IrWNSLq2gv_CskghMQwBEs5o7NZRJJQ6Ykn755xf-n06ckafZu7oEi9NIKEGNkG_TWS5WXixBZGe5GK6iYZyCjNcID2gW09dTAJuoPqZqnr_tq-Hm0x3snpeE0z7qppnWCVX9c?purpose=inline)

[redhat.com](https://www.redhat.com/en/blog/enterprise-kubernetes-with-openshift-part-one?utm_source=chatgpt.com)

### **Important features of OpenShift 4.x**

**1. Operator-based architecture**

Operators manage installation, configuration, upgrades, and health of cluster components.

**2. Machine Config Operator (MCO)**

Manages node-level configuration, including operating system settings and systemd configurations.

**3. Cluster Version Operator (CVO)**

Manages OpenShift cluster upgrades and version lifecycle.

**4. Cluster Operators**

Manage different OpenShift platform services.

Examples:

- Authentication Operator.
- Network Operator.
- Monitoring Operator.
- Storage Operator.
- Ingress Operator.

**5. CRI-O**

OpenShift uses CRI-O as its container runtime by default.

**6. RHCOS**

Red Hat Enterprise Linux CoreOS is the standard operating system for OpenShift 4.x cluster nodes.

**Interview answer:**

OpenShift 4.x uses a Kubernetes Operator-based architecture. Operators automate the management of cluster components, upgrades, configurations, and application lifecycle. It also uses RHCOS and CRI-O.

## **8. Kubernetes vs OpenShift Components**

Let's understand the equivalent components in both platforms.

| Kubernetes            | OpenShift                                                        |
| --------------------- | ---------------------------------------------------------------- |
| kubectl               | oc                                                               |
| Namespace             | Project (OpenShift adds project-specific functionality)          |
| Ingress               | Route and Ingress                                                |
| Deployment            | Deployment                                                       |
| Service               | Service                                                          |
| ConfigMap             | ConfigMap                                                        |
| Secret                | Secret                                                           |
| PersistentVolume      | PersistentVolume                                                 |
| PersistentVolumeClaim | PersistentVolumeClaim                                            |
| Container runtime     | CRI-O by default                                                 |
| Dashboard (optional)  | OpenShift Web Console                                            |
| Kubernetes Operators  | OperatorHub and OLM integration                                  |
| CNI networking        | OpenShift SDN historically; OVN-Kubernetes default in modern OCP |

**Important interview question:**

What is the difference between Ingress and Route?

**Answer:**

Ingress is a Kubernetes resource used to manage external HTTP/HTTPS access to services.

Route is an OpenShift resource that exposes a Service externally through the OpenShift Ingress Controller.

Example:

```
oc expose service my-app
```

This creates a Route for the service.

## **9. Control Plane and Worker Nodes**

### **Control Plane Node**

Control Plane Nodes are responsible for managing the cluster.

Main responsibilities:

- API request processing.
- Cluster state management.
- Pod scheduling.
- Resource management.
- Maintaining desired cluster state.

Main components:

| Component             | Responsibility            |
| --------------------- | ------------------------- |
| API Server            | Handles API requests      |
| etcd                  | Stores cluster state      |
| Scheduler             | Schedules Pods            |
| Controller Manager    | Maintains desired state   |
| OpenShift Controllers | Manage platform resources |

### **Worker Node**

Worker Nodes execute application workloads.

Main components:

| Component  | Responsibility                                |
| ---------- | --------------------------------------------- |
| Kubelet    | Communicates with API Server and manages Pods |
| CRI-O      | Runs containers                               |
| Networking | Handles Pod networking                        |
| Pods       | Run application containers                    |

**Practical example:**

When you deploy an application:

1. You execute an `oc apply` command.
2. API Server receives the request.
3. The desired configuration is stored in etcd.
4. Scheduler selects a suitable Worker Node.
5. Kubelet receives the Pod specification.
6. CRI-O starts the containers.
7. Application starts running inside the Pod.

## **10. Master Node Components**

Master Nodes are now commonly called **Control Plane Nodes** in OpenShift 4.x.

They contain the main Kubernetes control plane components.

### **Important components**

1. API Server.
2. etcd.
3. Scheduler.
4. Controller Manager.
5. OpenShift-specific controllers and Operators.

**Responsibilities:**

- Cluster management.
- Scheduling workloads.
- Managing cluster resources.
- Maintaining application desired state.
- Processing user and automation requests.

**Interview question:**

Can application Pods run on Control Plane Nodes?

**Answer:**

Yes, technically they can, depending on the node configuration and scheduling rules. However, in standard production clusters, application workloads are generally scheduled on Worker Nodes to keep the Control Plane dedicated to cluster management.

## **11. API Server**

The **Kubernetes API Server** is the main communication point of the OpenShift cluster.

All cluster management operations go through the API Server.

Examples:

- Creating Pods.
- Deleting Deployments.
- Updating ConfigMaps.
- Checking application status.
- Managing Services.

### **Responsibilities**

- Accepts API requests.
- Performs authentication.
- Performs authorization.
- Validates requests.
- Updates cluster state in etcd.
- Provides API access to Kubernetes resources.

### **Example**

```
oc get pods
```

When you execute this command:

1. `oc` communicates with API Server.
2. API Server authenticates and authorizes the request.
3. It retrieves the requested information.
4. Pod information is returned to the CLI.

**Interview answer:**

API Server is the central communication component of Kubernetes and OpenShift. It receives requests from users and internal components and provides access to cluster resources.

## **12. etcd**

**etcd** is a distributed key-value database used by Kubernetes and OpenShift to store cluster configuration and state.

It stores information such as:

- Pod configurations.
- Deployment configurations.
- Services.
- Secrets.
- ConfigMaps.
- Node information.
- Cluster metadata.

### **Important points**

- etcd stores cluster state.
- It is a distributed database.
- It uses the Raft consensus algorithm.
- It provides consistency across cluster members.
- It is critical for cluster operation.

### **Example**

Suppose you create a Deployment with three replicas.

The desired configuration is stored in etcd.

If one Pod crashes, Kubernetes controllers detect the difference between the desired and actual state and create another Pod.

### **etcd backup command**

OpenShift provides the `cluster-backup.sh` script for backing up etcd.

Example:

```
sudo /usr/local/bin/cluster-backup.sh /home/core/backup
```

**Interview answer:**

etcd is a distributed key-value store that maintains the Kubernetes cluster state and configuration. It is a critical component, so regular backups are important for disaster recovery.

## **13. Scheduler**

The **Kubernetes Scheduler** is responsible for selecting the appropriate Worker Node for newly created Pods.

It does not directly run containers. It decides where Pods should run.

### **Responsibilities**

- Checks available nodes.
- Evaluates CPU and memory resources.
- Checks node selectors.
- Checks taints and tolerations.
- Considers affinity and anti-affinity.
- Selects a suitable node.

### **Example**

Suppose you have three Worker Nodes:

| Node     | Available CPU | Available Memory |
| -------- | ------------- | ---------------- |
| Worker 1 | 2 CPU         | 4 GB             |
| Worker 2 | 4 CPU         | 8 GB             |
| Worker 3 | 1 CPU         | 2 GB             |

You create a Pod requiring 2 CPU and 4 GB memory.

Scheduler evaluates available resources and selects an eligible node.

**Interview answer:**

Scheduler assigns newly created Pods to suitable Worker Nodes based on resource availability, node affinity, taints, tolerations, and scheduling policies.

## **14. Controller Manager**

Controller Manager runs controllers that continuously monitor the cluster and maintain the desired state.

It compares:

- Desired state.
- Actual state.

If there is a difference, it takes corrective action.

### **Examples**

**Deployment Controller:**

Ensures the required number of application replicas are running.

**Node Controller:**

Monitors the health of Worker Nodes.

**ReplicaSet Controller:**

Maintains the required number of Pod replicas.

**Job Controller:**

Ensures Jobs complete successfully.

### **Practical example**

Suppose your Deployment has three replicas.

Current situation:

- Pod 1: Running.
- Pod 2: Running.
- Pod 3: Crashed.

The controller detects that only two replicas are running and creates another Pod to maintain three replicas.

**Interview answer:**

Controller Manager runs different controllers that continuously monitor the cluster state and take corrective actions to maintain the desired configuration.

## **15. Kubelet and Kube-proxy**

### **A. Kubelet**

Kubelet is an agent running on every Worker Node.

It communicates with the API Server and ensures that the Pods assigned to that node are running as expected.

**Responsibilities:**

- Receives Pod specifications.
- Communicates with the container runtime.
- Starts and stops containers through the runtime.
- Performs health checks.
- Reports node and Pod status.
- Mounts required volumes.

**Example:**

If a Pod is assigned to Worker Node 1, Kubelet on Worker Node 1 ensures that the Pod is running according to its specification.

### **B. Kube-proxy**

Kube-proxy traditionally runs on each node and manages Service networking by configuring network rules.

**Responsibilities:**

- Maintains Service networking.
- Handles traffic forwarding.
- Provides connectivity between Services and Pods.
- Supports load distribution across Pod endpoints.

**Important OpenShift point:**

Modern OpenShift clusters use OVN-Kubernetes networking by default. Kube-proxy functionality can be implemented by the networking layer, so you should not assume a standalone kube-proxy process is present.

**Interview answer:**

Kubelet manages Pods on individual nodes, while kube-proxy traditionally handles Kubernetes Service networking and traffic forwarding.

## **16. CRI-O Container Runtime**

**CRI-O** is a lightweight container runtime designed specifically for Kubernetes.

OpenShift uses CRI-O as its default container runtime.

It is responsible for running and managing containers.

### **Responsibilities**

- Pulls container images.
- Creates containers.
- Starts and stops containers.
- Manages container lifecycle.
- Works with Kubernetes through the Container Runtime Interface (CRI).

### **How it works**

[Kubernetes Architecture Explained (2026 Updated Edition)](https://images.openai.com/static-rsc-4/HYBsV_f1ZyjqOFOEg2k3IjMH5s7l9pV6nMe5Tm_8ADch71Y2bo_y9C4FFMFxN9TvfM0I5YhHjHzjGWZb8-sJvRdVn8yll7b746F2U0sARdmdWNHATUWiuxaF6eMYnSgrihDdpqVx7T2BslDF7l6-veOEnt62qePywLl8ls2GwyQ?purpose=inline)

[devopscube.com](https://devopscube.com/kubernetes-architecture-explained/?utm_source=chatgpt.com)

1. User creates a Pod.
2. API Server receives the request.
3. Scheduler assigns the Pod to a Worker Node.
4. Kubelet receives the Pod specification.
5. Kubelet communicates with CRI-O.
6. CRI-O pulls the image if required.
7. CRI-O creates and starts the container.

### **CRI-O vs Docker**

| CRI-O                                  | Docker                                     |
| -------------------------------------- | ------------------------------------------ |
| Designed for Kubernetes                | General-purpose container platform         |
| Implements CRI                         | Does not directly implement Kubernetes CRI |
| Used as default runtime in OpenShift   | Not the default OpenShift runtime          |
| Lightweight Kubernetes-focused runtime | Provides Docker CLI, Engine and tooling    |

**Interview answer:**

CRI-O is a Kubernetes-compatible container runtime used by OpenShift to pull container images and manage container lifecycle operations.

## **17. OpenShift Operators**

**Operators** are software extensions that automate the installation, configuration, management, and upgrades of applications and cluster components.

Operators use Kubernetes Custom Resources and Custom Controllers.

### **Why do we need Operators?**

Without Operators, administrators may need to manually:

- Install applications.
- Configure resources.
- Perform upgrades.
- Monitor application health.
- Recover from failures.

Operators automate these activities.

### **Important Operator components**

**1. Custom Resource Definition (CRD)**

Defines a new resource type in Kubernetes.

**2. Custom Resource (CR)**

An actual instance of a resource defined by a CRD.

**3. Operator Controller**

Monitors Custom Resources and performs the required actions.

**4. Operator Lifecycle Manager (OLM)**

Helps install, update, and manage Operators in OpenShift.

### **Examples of OpenShift Operators**

- Cluster Version Operator.
- Machine Config Operator.
- Cluster Monitoring Operator.
- Ingress Operator.
- Authentication Operator.
- Storage Operators.

### **Example**

Suppose you install a monitoring Operator.

1. Install the Operator through OperatorHub.
2. Create the required Custom Resource.
3. Operator detects the resource.
4. Operator creates and configures the required components.
5. Operator continuously monitors the application.

**Interview answer:**

Operators automate application and cluster component lifecycle management. They use Custom Resources and Controllers to manage installation, configuration, upgrades, and health monitoring.

## **18. OpenShift Web Console**

OpenShift Web Console is a browser-based graphical interface used to manage OpenShift clusters and applications.

It provides two major perspectives:

### **A. Administrator Perspective**

Used by cluster administrators.

Features:

- Cluster overview.
- Node management.
- Project management.
- Operator installation.
- Monitoring.
- Networking.
- Storage.
- User and role management.
- Cluster updates.

### **B. Developer Perspective**

Used by application developers.

Features:

- Application deployment.
- Topology view.
- Pod management.
- Deployment management.
- Logs.
- Application events.
- Routes and Services.
- ConfigMaps and Secrets.

[Onboarding guide to OCP4 - Red Hat Customer Portal](https://images.openai.com/static-rsc-4/Ar8XT4DDsIKO6lK6UlIp88w2mgzu8HKnA83LS6grDaSa3pTNW_lqfR6_vTWnT1oTkTYjiY60V6IBMWCIsCcnEiHFXYkonUiIr-uduZASJw1Aj70TDZE0M6EBck-GxmmwQ4ctviQ0aEn0VAh35Xknm181Q0U_HZ5T96Jxwe0TTd4?purpose=inline)

[access.redhat.com](https://access.redhat.com/articles/6333931?utm_source=chatgpt.com)

**Interview answer:**

OpenShift Web Console is a graphical interface that allows developers and administrators to manage cluster resources, deploy applications, monitor workloads, and troubleshoot issues without using only CLI commands.

## **19. OpenShift CLI (oc)**

**oc stands for OpenShift Command Line Interface.**

It is used to interact with OpenShift clusters through terminal commands.

It supports Kubernetes commands and provides additional OpenShift-specific functionality.

### **Important oc commands**

**Cluster information**

```
oc version
oc cluster-info
oc whoami
oc status
```

**Login and logout**

```
oc login https://api.cluster.example.com:6443
oc logout
```

**Projects and namespaces**

```
oc get projects
oc project my-project
oc new-project dev-project
oc get namespaces
```

**Pods**

```
oc get pods
oc get pods -o wide
oc describe pod pod-name
oc logs pod-name
oc logs -f pod-name
oc delete pod pod-name
```

**Deployments**

```
oc get deployments
oc describe deployment app-name
oc scale deployment app-name --replicas=3
oc rollout status deployment app-name
oc rollout history deployment app-name
oc rollout undo deployment app-name
```

**Services and Routes**

```
oc get svc
oc get routes
oc expose service app-name
```

**Resources**

```
oc get all
oc get events
oc get nodes
oc get secrets
oc get configmaps
```

**Apply YAML files**

```
oc apply -f deployment.yaml
oc delete -f deployment.yaml
```

**Execute commands inside a Pod**

```
oc exec -it pod-name -- /bin/bash
```

If Bash is unavailable:

```
oc exec -it pod-name -- /bin/sh
```

**Important interview question: What is the difference between kubectl and oc?**

- `kubectl` is the standard Kubernetes CLI.
- `oc` is the OpenShift CLI.
- `oc` supports standard Kubernetes operations and additional OpenShift-specific commands.

## **20. OpenShift Projects and Namespaces**

### **What is a Namespace?**

A Namespace is a logical separation mechanism used to organize Kubernetes resources inside a cluster.

It allows multiple teams and applications to use the same cluster while keeping resources logically separated.

Example:

- dev
- uat
- staging
- production

### **What is a Project?**

A Project is an OpenShift concept built on top of Kubernetes Namespace.

It provides additional features such as:

- User access management.
- Role-Based Access Control.
- Resource quotas.
- Project-specific configuration.
- Resource isolation.

### **Project vs Namespace**

| Namespace                  | Project                                                 |
| -------------------------- | ------------------------------------------------------- |
| Kubernetes resource        | OpenShift abstraction                                   |
| Provides logical isolation | Provides namespace plus additional management features  |
| Created using kubectl      | Commonly created using oc                               |
| Kubernetes RBAC            | OpenShift project-specific access controls and policies |

### **Important commands**

**List projects**

```
oc get projects
```

**Create project**

```
oc new-project dev-project
```

**Switch project**

```
oc project dev-project
```

**Get current project**

```
oc project
```

**Delete project**

```
oc delete project dev-project
```

**List namespaces**

```
oc get namespaces
```

**Interview answer:**

A Namespace is used to logically separate resources in Kubernetes. An OpenShift Project is an enhanced Namespace that provides additional features for access control, resource management, and team collaboration.

# **Important OpenShift Interview Questions**

Use these questions to test your understanding of the above topics.

**Practice questions**

0/15 answers viewed

1\. What is OpenShift?

Show answer

2\. What is the main difference between Kubernetes and OpenShift?

Show answer

3\. What are the main components of the Control Plane?

Show answer

4\. What is the role of etcd?

Show answer

5\. What happens when a Pod crashes?

Show answer

6\. What is the role of Scheduler?

Show answer

7\. What is the role of Kubelet?

Show answer

8\. What is CRI-O?

Show answer

9\. What is an Operator?

Show answer

10\. What is the difference between Project and Namespace?

Show answer

11\. What is the difference between Route and Service?

Show answer

12\. What is the difference between oc and kubectl?

Show answer

13\. What is the Machine Config Operator?

Show answer

14\. What is the Cluster Version Operator?

Show answer

15\. What is OKD?

Show answer

Show all answers

# **Practical commands – Quick revision**

| Task                  | Command                   |
| --------------------- | ------------------------- |
| Check cluster version | `oc version`              |
| Check cluster status  | `oc status`               |
| List nodes            | `oc get nodes`            |
| List Pods             | `oc get pods`             |
| List projects         | `oc get projects`         |
| List namespaces       | `oc get ns`               |
| Check deployments     | `oc get deploy`           |
| Check services        | `oc get svc`              |
| Check routes          | `oc get routes`           |
| Describe Pod          | `oc describe pod NAME`    |
| View Pod logs         | `oc logs NAME`            |
| Check events          | `oc get events`           |
| Check Operators       | `oc get clusteroperators` |
| Check node details    | `oc describe node NAME`   |
| Check current user    | `oc whoami`               |

## **Recommended learning sequence**

1. OpenShift Fundamentals (this section).
2. OpenShift Cluster Architecture and Components.
3. Projects, Namespaces and RBAC.
4. Pods, Deployments and ReplicaSets.
5. Services, Routes and Networking.
6. ConfigMaps and Secrets.
7. Persistent Volumes and Storage.
8. Builds, ImageStreams and Image Registries.
9. OpenShift Deployment Strategies.
10. OpenShift Troubleshooting.
11. OpenShift Monitoring and Logging.
12. OpenShift CI/CD with Jenkins, Tekton and Argo CD.

**Interview preparation tip:** Don't just memorize definitions. Be ready to explain the complete flow of how a developer deploys an application, how a Pod gets scheduled, how CRI-O starts its container, and how OpenShift maintains the desired number of replicas. These practical explanations are particularly important for DevOps Engineer interviews.
