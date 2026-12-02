# Project 2: Deploying Microservices on Amazon EKS

### **Sub-step 1.1 — Verify / install AWS CLI** 

**High-level overview:** The AWS CLI is our “remote control” for AWS. We need it installed so we can authenticate and target **us-east-1** in later steps.

The AWS CLI was installed so I did not need to install it.

![image1](screenshots/image1.png)

### **Sub-step 1.2 — Install `eksctl`** 

**High-level overview:** `eksctl` is the quickest way to create and manage EKS clusters. Getting it installed now lets us provision the cluster in **us-east-1** with one command later.

![image2](screenshots/image2.png)

### **Sub-step 1.3 — Install `kubectl`** 

**High-level overview:** `kubectl` is the CLI that talks directly to your Kubernetes cluster. We’ll need it to verify nodes, deploy resources, and watch logs once EKS is up.

![image3](screenshots/image3.png)

`![image4](screenshots/image4.png)`

### **1.4 Verify PATH includes /opt/homebrew/bin**

### Sub-step 4.2 — (Only if needed) Add /opt/homebrew/bin to PATH for zsh

`verification`  
**This step was not needed for my project.** 

### **Phase 2 — Set Up AWS CLI Credentials**

**High-level overview:** We’ll connect your local machine to your AWS account and lock the default region to **us-east-1** so all future commands target the right place.

In this step you will see an error in the screenshot because I entered yes for the region. The correction is also in the screenshot

### **Sub-step 2.1 — Run `aws configure`**

**High-level overview:** This securely stores your access keys and default settings under `~/.aws/credentials` and `~/.aws/config`.

![image5](screenshots/image5.png)

### **Sub-step 2.2 — Quick verify**

**High-level overview:** Confirm the CLI is pointed at the correct account and region.

![image6](screenshots/image6.png)

### **Phase 3 — Create the EKS Cluster**

**High-level overview:** We’ll provision your Kubernetes control plane and a managed worker node group in **us-east-1**. This gives us the foundation to deploy and scale apps.

### **Step 3 — Create the cluster with `eksctl`**

**High-level overview:** One command builds the cluster (**enterprise-cluster**) and a managed node group (**standard-workers**) using `t3.medium` instances.

# **![image7](screenshots/image7.png)**

### **Step 4 — Verify the Cluster Creation**

**High-level overview:** Now that the control plane is up, we’ll point `kubectl` at your new cluster in **us-east-1** and confirm your worker nodes are registered and ready.

### **Sub-step 4.1 — Update `kubectl` context**

**High-level overview:** This writes/updates your kubeconfig so `kubectl` can talk to the **enterprise-cluster** in **us-east-1**.

**My Cluster is in us-east 2**

![image8](screenshots/image8.png)

Check active nodes:

![image9](screenshots/image9.png)

### **Step 5 — Install Helm**

**High-level overview:** Helm is the package manager for Kubernetes. We’ll install it so you can deploy the WordPress microservice with a single command and manage upgrades/rollbacks easily.

### **Sub-step 5.1 — Install Helm (as in your docs)**

**High-level overview:** This script downloads and installs Helm 3 on macOS.

![image10](screenshots/image10.png)

### **Sub-step 5.2 — Verify Helm**

**High-level overview:** Confirm Helm is on your PATH and ready to use with your cluster.

![image11](screenshots/image11.png)

### 

### **Sub-step 6.1: Create the Helm chart skeleton**

**High-level overview:** We’ll generate a ready-to-edit Helm chart called **`my-microservice`**. This gives us the standard folders (`templates/`, `charts/`) and a `values.yaml` we’ll customize for WordPress in the next sub-step.

![image12](screenshots/image12.png)

![image13](screenshots/image13.png)

### **Sub-step 6.2: Edit `values.yaml` for WordPress**

**High-level overview:** We’ll customize the chart defaults so it deploys a WordPress container, exposes it via a LoadBalancer, and requests basic CPU/memory with persistence enabled.

![image14](screenshots/image14.png)

### 

### 

### **Step 7 — Deploy the microservice with Helm**

**High-level overview:** This installs your Helm chart (**my-microservice**) into the cluster in **us-east-1**, creating the Deployment, Service (LoadBalancer), and PVC defined in `values.yaml`.

### **Sub-step 7.1 — Install the chart**

**High-level overview:** This turns your chart into live Kubernetes objects.

![image15](screenshots/image15.png)

### **Step 8 — Verify the Microservices Deployment**

**High-level overview:** We’ll confirm the Helm release (**my-microservice**) installed correctly and see a summary of created resources/events before moving on.

### **Sub-step 8.1 — Check Helm release status**

**High-level overview:** This shows whether the release is deployed and any notes or warnings from the install.

![image16](screenshots/image16.png)

### 

### **Step 9 — Implement Horizontal Pod Autoscaler (HPA)**

### **Sub-step 9.1 — Create the `hpa.yaml` file**

**High-level overview:** We’ll add an HPA manifest so Kubernetes can auto-scale pods based on CPU. Creating the file now sets us up to paste the configuration next.

![image17](screenshots/image17.png)

### **Sub-step 9.2: Add HPA configuration**

**High-level overview:** We’ll define an HPA that scales pods between 1–5 replicas when average CPU crosses 50%. This gives your app elasticity under load.

![image18](screenshots/image18.png)

### **Sub-step 9.3: Apply the HPA**

**High-level overview:** This sends the HPA manifest to the cluster so Kubernetes can start monitoring CPU and scale pods between 1–5 replicas.

![image19](screenshots/image19.png)

### 

### **Step 10: Test Autoscaling Using Siege**

* **What this step does:** You use Siege to generate load on the WordPress service to test HPA functionality.  
* **Why it's important:** Testing autoscaling helps ensure your application can dynamically adjust to traffic changes.  
  Run Siege:

![image20](screenshots/image20.png)

Monitor HPA and Pods:

![image21](screenshots/image21.png)

### **Step 11 — Connect to WordPress via the LoadBalancer**

**High-level overview:** We’ll grab the external URL that EKS exposed for your Service and open it in a browser. This confirms the app is reachable from the internet.

### **Sub-step 11.1 — Get the external hostname**

**High-level overview:** This prints the public address of your Service so you can visit the site.

# **![image22](screenshots/image22.png)**

### **Sub-step 11.2: Open the site in your browser** 

**High-level overview:** We’ll launch the WordPress service URL so you can see the app responding over the internet.  
![image23](screenshots/image23.png)  
![image24](screenshots/image24.png)

# 

# 

# 

# 

### **Step 12 — Clean up resources (optional)**

### **Sub-step 12.1 — Delete app resources from the cluster**

**High-level overview:** This removes everything you created in the **default** namespace (Deployment, Service, Pods, etc.) so you don’t leave workloads running. We’ll delete the cluster itself in the next sub-step.

# **![image25](screenshots/image25.png)**

# 

### **Step 12 — Sub-step 12.2: Delete the EKS cluster (eksctl)**

**High-level overview:** This tears down the EKS control plane and the managed node group, and cleans up the CloudFormation stacks that `eksctl` created in **us-east-1**. It removes the VPC/subnets/security groups that belong to the cluster (unless you attached extra resources to them).

![image26](screenshots/image26.png)

### **13\.  Bonus: Grafana and Prometheus GUI monitoring** 

![image27](screenshots/image27.png)![image28](screenshots/image28.png)

### **Summary \- What We Did and Why**

1. **Install Required CLI Tools**  
   * **What we did:** Installed the AWS CLI, `eksctl`, `kubectl` (v1.36.1), and `helm` (v3.16.3) on Windows 11 and configured the system PATH.  
   * **Why we did it:** These tools enable local terminal commands to interact with AWS services, build EKS clusters, manage Kubernetes objects, and deploy Helm charts.  
2. **Configure AWS Credentials and Region**  
   * **What we did:** Ran `aws configure` and verified account access with `aws sts get-caller-identity`, targeting `us-east-2` (Ohio).  
   * **Why we did it:** Authenticating locally grants the CLI permission to create and manage resources in your AWS account within the chosen region.  
3. **Create the Amazon EKS Cluster**  
   * **What we did:** Executed `eksctl create cluster` to provision `enterprise-cluster` in `us-east-2` with three `t3.medium` worker nodes.  
   * **Why we did it:** The EKS cluster provides the Kubernetes control plane and underlying EC2 compute capacity needed to host containerized applications.  
4. **Verify Cluster Nodes**  
   * **What we did:** Ran `kubectl get nodes` to confirm all three `t3.medium` nodes joined the cluster in `Ready` status.  
   * **Why we did it:** Verifying node readiness confirms that the worker pool is healthy and can schedule incoming application pods.  
5. **Verify Helm Installation**  
   * **What we did:** Ran `helm version` to confirm Helm v3.16.3 was installed and properly connected to the cluster.  
   * **Why we did it:** Helm acts as the package manager for Kubernetes, simplifying multi-resource deployments into a single configurable chart.  
6. **Create the Helm Chart Scaffold**  
   * **What we did:** Generated a starter chart directory (`my-microservice`) containing `Chart.yaml`, `values.yaml`, and the `templates/` folder.  
   * **Why we did it:** Scaffolding establishes the standard Kubernetes manifest structure needed to package and customize the application.  
7. **Configure `values.yaml` for WordPress**  
   * **What we did:** Updated `my-microservice/values.yaml` to deploy the `wordpress` container image, expose port `80` via a `LoadBalancer` service, allocate `10Gi` of persistent storage, and define CPU/memory requests (`300m` CPU / `512Mi` memory) and limits.  
   * **Why we did it:** Customizing `values.yaml` configures the application image, provisions an external AWS LoadBalancer for internet access, and sets baseline CPU requests required for auto-scaling calculations.  
8. **Lint, Deploy, and Verify the WordPress Release**  
   * **What we did:** Validated chart syntax with `helm lint`, deployed the release with `helm install my-microservice ./my-microservice`, and checked `helm status my-microservice` and `kubectl get pods`.  
   * **Why we did it:** Linting catches YAML syntax errors before deployment, and verifying pod status confirms the WordPress container launched without crashes.  
9. **Configure and Apply the Horizontal Pod Autoscaler (HPA)**  
   * **What we did:** Created `hpa.yaml` targeting Deployment `my-microservice` (`minReplicas: 1`, `maxReplicas: 5`, target CPU utilization: `50%`) and applied it with `kubectl apply -f hpa.yaml`.  
   * **Why we did it:** The HPA automatically scales the number of WordPress pods up when CPU demand exceeds 50% and scales them back down when traffic subsides.  
10. **Connect to WordPress via the AWS LoadBalancer**  
    * **What we did:** Retrieved the external AWS Classic LoadBalancer DNS hostname (`a560b95dc80df4150b1822744d8dcd0e-1225200541.us-east-2.elb.amazonaws.com`) and opened the WordPress setup screen in the browser.  
    * **Why we did it:** Accessing the public ELB URL confirmed end-to-end external routing from the internet through the AWS LoadBalancer to the WordPress pod.  
11. **Run Load Testing and Validate Auto-Scaling**  
    * **What we did:** Deployed `siege` and `load-generator` pods to send sustained HTTP requests to `/wp-admin/install.php` and monitored `kubectl get hpa -w` and `kubectl get pods` as CPU crossed 50% and replica counts increased above 1\.  
    * **Why we did it:** Simulating high traffic verified that the Metrics Server reported live CPU spikes and that the HPA dynamically created additional WordPress pods under load.  
12. **Tear Down and Validate AWS Resource Deletion**  
    * **What we did:** Deleted the load-test pods, removed the HPA and Helm releases, ran `eksctl delete cluster --name enterprise-cluster --region us-east-2`, and verified across EKS, CloudFormation, EC2, ELB, and EBS that all billable resources were deleted.  
    * **Why we did it:** Terminating the cluster, load balancer, and storage volumes prevents ongoing hourly AWS charges once testing is complete.  
13. **Monitor Metrics with Prometheus and Grafana**  
    * **What we did:** Installed `kube-prometheus-stack` in the `monitoring` namespace and forwarded local ports (`3000` for Grafana and `9090` for Prometheus) to view live pod CPU graphs and HPA replica metrics.  
    * **Why we did it:** Prometheus scrapes real-time cluster and container telemetry, while Grafana visualizes CPU spikes and pod scaling behavior on live dashboards.

### **Lessons Learned**

* **Browsers Do Not Expand Terminal Variables:** Entering `http://$LB_URL` directly into the browser address bar triggered a web search because browsers cannot interpret bash shell variables. Printing the full `.elb.amazonaws.com` hostname first or launching it via `start` in Git Bash resolved the issue.  
* **HPA Requires Defined CPU Requests:** Kubernetes cannot calculate a 50% CPU utilization target unless `resources.requests.cpu` is configured in `values.yaml`. Without a baseline CPU request, the HPA reports `<unknown>` and will not scale pods.  
* **Load Tests Must Trigger Actual Processing:** Sending requests to the root path returned a lightweight redirect that barely consumed CPU. Targeting `/wp-admin/install.php` forced the PHP engine inside the container to process each request, driving CPU past 50% and triggering auto-scaling.  
* **Unsaved Editor Tabs Block File Updates:** Creating an empty `hpa.yaml` tab in VS Code before writing to the file from the terminal kept a blank unsaved buffer open. Closing the unsaved tab first allowed the file contents on disk to appear properly.  
* **Verify Cloud Teardown Across Multiple Services:** Deleting an EKS cluster happens in stages through AWS CloudFormation. Checking EKS, CloudFormation, EC2, ELB, and EBS afterward confirms no orphaned load balancers or storage volumes remain active.
