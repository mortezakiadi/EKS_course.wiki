Welcome to the EKS_course wiki!

# Module 1:
Useful Links
-------------

1) [12-Factor App](https://12factor.net/) and [CNCF landscape](https://landscape.cncf.io/)

2) [OCI Image Spec](https://github.com/opencontainers/image-spec/releases/download/v1.0.1/oci-image-spec.-v1.0.1.pdf)

3) [Raft](https://github.com/etcd-io/etcd/tree/master/raft)

------------

4) **Static Provisioning:**

<img width="739" alt="image" src="https://user-images.githubusercontent.com/78783675/159196127-fd2678d9-f2b8-4e99-95a6-bd384b2bd2bd.png">


5) **Pod to Node Affinity**

<img width="834" alt="image" src="https://user-images.githubusercontent.com/78783675/159197239-f06ae4b8-31dc-4338-b240-eb0b3f18cbe4.png">

6) **Pod to Pod (affinity and anti-affinity)**

<img width="834" alt="image" src="https://user-images.githubusercontent.com/78783675/159836103-3a61a764-af66-4dd5-b5eb-549b606881e5.png">


# Module 2:

Useful Links:
--------------

1) [EKS Best Practices](https://aws.github.io/aws-eks-best-practices/reliability/docs/)

2) [Open Source at AWS](https://aws.github.io/)

3) [Amazon EKS optimized Amazon Linux AMI versions](https://docs.aws.amazon.com/eks/latest/userguide/eks-linux-ami-versions.html)

4) [Admission Controllers](https://kubernetes.io/blog/2019/03/21/a-guide-to-kubernetes-admission-controllers/)

---------------

5) **EKS Interfaces**

<img width="1022" alt="image" src="https://user-images.githubusercontent.com/78783675/159197787-ddd36791-e751-4499-8601-4cc7daa4864b.png">


# Module 3:

Useful links
------------

1) [eksctl documentation](https://eksctl.io/)

------------

2) **Creating a docker image on the Cloud9 server:**

> 2-1) Create m3 folder

> 2-2) cd m3

> 2-3) Copy files into m3 folder

> 2-4) What is inside each file?

> 2-5) docker images

> 2-6) docker build -t myapp .

> 2-7) docker images

> 2-8) docker run  - - name container1 -dp 8080:80 myapp

> 2-9) preview

------------------------

3) **Checking the prerequisites to create a cluster:**

> 3-1) We need to 3 roles:
> A role to create a cluster
> A role to be assigned to the control plane servers
> A role to be assigned to the worker nodes

> 3-2) We need to have the VPC to locate the worker nodes and Load balancer:
> Use instruction in this link:
> [VPC link](https://docs.aws.amazon.com/eks/latest/userguide/create-public-private-vpc.html)
> (https://docs.aws.amazon.com/eks/latest/userguide/create-public-private-vpc.html)
> Let's review how a VPC that we have created for this class looks like (NAT instances, public subnets, private subnets)

---------------------------

**4) Creating Control Plane**

(in a different browser)-->  switch role --> Switch role to ``EKSClusterCreator``

Create EKS cluster: Name —> `MyCluster`

Role: this is the Role that the EKS will use to use your account—> Select `EKSClusterRole`

`Secret Encryption`—> If we want to use Envelop encryption, we use this feature 

In the `VPC`, we select the VPC that we have created before and in the subnet—> this is not about worker node subnets, this is about the subnets that Control Plane will put its ENI on them, we keep them all subnets for now

`Security Group`:—> that is about the SG that we put for the worker nodes—> for now we leave that out 

`For endpoint`—> select: public and private —>(See the advanced setting for security group)

`Logging`—> all Disabled for now —> we enable them later

Click on `Create`

After the cluster is created we see the following information:

`API server endpoint`

`Certificate Authority `

Both of them are available to you through console when you the EKS control plane is created 

-------------------

5) **Installing the tools on the Cloud9 server:**

> 5-1) Installing aws cli:

> `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`

> `unzip awscliv2.zip`

> `sudo ./aws/install`

> `aws  —version`

> 5-2) Checking the Cloud9 instance role:

> `aws sts get-caller-identity `

> 5-3 ) If it is not already assigned: Assign "Cloud9-wks" to the Cloud9 server (it has full admin access)

> and check if that role is assigned to the instance: 

> `aws sts get-caller-identity`

> 5-4) To fix the problem: In the cloud9 page —> settings (on the right side)—> AWS Setting—> Credentials—> disable AWS managed temporary credentials. Check the assigned role again:
> `aws sts get-caller-identity`

> 5-5) install kubectl 

> `curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

> `chmod +x kubectl`

> `sudo mv kubectl /usr/local/bin`

> `kubectl version  -short`

-------------------

6: **Updating the KubeConfig file on the Cloud9 server:**

> 6-1)  At this point there is no API server configuration on the Cloud9 server:

> `kubectl version --short `

> 6-2) To configure that we use aws cli. First we check what we can do with the `aws eks` command. Run:
>  `aws eks help`

> The two following commands are useful:

> To see the number of clusters and they names --> `list-clusters`
> To create and configure the kubeconfig file --> `update-kubeconfig`


> 6-3)  So we run the following commands:

>  `aws eks list-clusters`

> 6-4) Now we want to look into the `kube config`. For that we run the following commands: 

> `cd ~`

> `ls -al`

> `aws eks update-kubeconfig  --name MyCluster`


> After above command a new folder `.kube` has been created and inside that we have the `config` file

> 6-5)  In the file, the context that is the ARN of the cluster has been added. If you `cat` the config file you see the certificate-authority-data: and server IP exactly the way they are in the console

-------------------

7: **Checking if the Cloud9 server can query the API server:**

> 7-1)  Run a command:

> `kubectl get nodes`

> We get login error. Why? 

> The issue is the role that we are running these commands now:

> 7-2) Let's check what role this server has:

> `aws sts get-caller-identity`

> You see that the assigned role is `Cloud9-wks`. This is not the role that Kubernetes knows.  Our Kubernetes only knows "EKSClusterCreator” role.

> 7-3) Let’s change the role of the Cloud9 server to the `EKSClusterCreator` and run the `kubectl get nodes` again

> 7-4) This time we do not get the error message. We get a message that no worker node is exists and that is fine.

> 7-5) To run another command to test, run:

>  `kubectl api-resources` 

-----------------

8: **Creating Worker Nodes**

> 8-1) Go to EKS in console —> select the `cluster`—> select `Configuration`—>select `Compute`—> `Add NodeGroup`

> `Name: MyEKSClusterNodeGroup1`

> Select role: `MyEKSClusterNodeRole`

> `Next`

> `2,6,2—> min, max, desire`

> Next step --> where the worker nodes will be located on —> best practice is to put the worker nodes in the private subnet(remove all the subnets and add the Private subnets)

> `Create`

> 8-2)  Now in the Cloud9 CLI:

> `Kubectl get nodes`

> Go to each EC2 instance of node, click on networking tab —> show there are many IPs assigned to the node
------------

# Module 4:


Useful links:
------------------

1) [OCI Image Spec](https://github.com/opencontainers/image-spec)


-------------------

**2) Creating a repo in ECR:**

> 2-1: Go to ECR in mgmt console

> 2-1: Navigate to the sidebar and select Repositories under ECR

> 2-3: Click on “`Create Repository`”

> 2-4: Notice the registry name (accountID….).  We want to create a repository inside a registry 

> 2-5: Let’s call it `myapp`

> 2-6: If you want to disable `image mutation`, enable “`Tag immutability`”. You can configure a repository to be immutable to prevent image tags from being overwritten. After the repository is configured for immutable tags, an error is returned if you attempt to push an image with a tag that is already in the repository.

> 2-7: In addition you can do image scanning —> this is a free feature. That uses the open source called  [Clair](https://github.com/quay/clair) 

> It helps in identifying software vulnerabilities in your container images by using the CVE (Common Vulnerabilities and Exposures) Database. 
> We “`enable`” it.

> 2-8: If you want to encrypt the repository, this is the time to select it, otherwise it will be unencrypted for the rest of its life. We keep it “`disabled`” for this demo.

> 2-9: `Create` the repository

> 2-10: click on `push commands`

> 2-11: Go to m3 folder, and copy and paste the commands in the that window to the Cloud9 console, staring with login all the way down

> 2-12: Show in the console the image is pushed to the repository 

> 2-13: Click on the details in the `Vulnerabilities` column. 

-----------------

3) **Use the image in ECR and create a pod:**

> 3-1)  We have an image in ECR, let’s deploy that app in the Kubernetes

> 3-2) Create a folder called “`m4`” folder in the Cloud9

> 3-3) Upload the `Deployment.yml` to “M4” folder in the Cloud9.

> 3-4)  `cd m4`

> 3-5)  Change the image path to the image we created in the ECR

> 3-6)  Run: 
> `kubectl get deployment` —> there is no deployment 

> 3-7) Run :

>  `kubectl apply -f deployment.yml`

> 3-8)  Run:

> `kubectl get deployment `

---------
4) **Helm**

> 4-1) We need to keep track of Kubernetes application's resources (package manager)

> <img width="664" alt="image" src="https://user-images.githubusercontent.com/78783675/159288555-84316ded-4d75-43eb-b82e-a0dd5d4f4828.png">

> 4-2) Helm Templates

> <img width="1052" alt="image" src="https://user-images.githubusercontent.com/78783675/159288876-67b445ff-fdc4-43da-bd57-a7f8816745a0.png">

> 4-3) Helm Releases vs Helm Revisions

> <img width="1336" alt="image" src="https://user-images.githubusercontent.com/78783675/159289534-a61b7615-b439-4ee7-9239-ee8d0b4901d2.png">

> 4-4) [Helm site](https://helm.sh/)

> 4-5) Click on the Charts link on the wen site —> In the `https://artifacthub.io/`, search for wordpress

-------

5) **Install the Helm in the Cloud9 server:**

> 5-1) The documentation to install helm is in this path:  `https://helm.sh/docs/intro/install/`

> The command to install the helm is: 

> `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash`

> 5-2) Type the following command to confirm the helm is installed:

> `helm version`

> 5-3) Check if any help repo is set:

> `helm repo list`

> 5-4) let’s add a repo to the local Helm. We add the EKS repo that the EKS team put together to install the applications related to the EKS by the helm charts:

> `https://github.com/aws/eks-charts`


> `helm repo add eks https://aws.github.io/eks-charts`

> 5-5) Check if any help repo is set now:

> `helm repo list`

> 5-6) Then you can search inside this added repo. Let’s search for the phrase "fluent" and see what it returns:

> `helm search repo eks fluent`

> 5-7) What you see is the path to the chart in the repo: `eks/aws-for-fluent-bit` . We need to use this path when we want to install that chart.

> 5-8) Let’s install fluent-bit now. If you are not familiar with the fluent-bit, that is a package that collects the logs from nodes. It’s a log collector.So it’s better we install that inside the `kube-system` namespace. Here is the way you install it:

> `helm install aws-for-fluent-bit --namespace kube-system eks/aws-for-fluent-bit`

> 5-9) Now you can check if fluent-bit has been deployed in the kube-system namespace:

> `kubectl get ds -n kube-system`

> 5-10) Let’s pretend one month has passed and now you want to upgrade the existing fluent-bit release:

> `helm upgrade aws-for-fluent-bit -n kube-system eks/aws-for-fluent-bit`

> 5-11)  What is changed in the revision #?

> 5-12) You can see the current release version by running:

>  `helm list  -n kube-system`

> or to see all releases in all namespaces: 

> `helm list -A`

> 5-13) You can see all the history of this release by running: 

> `helm history  -n kube-system aws-for-fluent-bit`

> 5-14) If you are not happy with this release you can rollback to previous release and before we run it, we can dry run the command:

> `helm rollback aws-for-fluent-bit 1 -n kube-system`
>  
> 5-15) Run `helm list -A` to see the current revision: now is revision 3

------

6) **Create a chart for your application**

> 6-1) Remember we had an application called `myapp`.I want to create a chart for that!

> 6-2) Create a Skelton for the chart:

> `helm create myapp`

> 6-3) A new directory is created, `cd` to it and see what is inside

> 6-4) There are lots of files in the templates' folder. Let's delete them all and replace/ copy the  `deployment.yml` to this folder

> 6-5) Now let’s try to install the same `myapp` again through helm this time and for that we run the following command:

> `cd myapp`


> `helm install myreleaseapp .`

> 6-6) It gives an error message:

> _Error: rendered manifests contain a resource that already exists. Unable to continue with install: Deployment "myapp" in namespace "default" exists_

> 6-7) Let's check that:

> `kubectl get deployment`

> 6-8) One way to fix this problem is to change the `deployment.yml` as shown below:

> `metadata:`

>   `name: {{ .Release.Name }}`


> 6-9) Let run the following command again:

> `helm install myreleaseapp .`

> 6-10) Run:
> ` kubectl get deploy`


# Module 5:

Useful links:
-------
Fluent Bit Integration in CloudWatch Container Insights for EKS:

> https://aws.amazon.com/blogs/containers/fluent-bit-integration-in-cloudwatch-container-insights-for-eks/

Workshops - Observability:

> https://awsworkshop.io/categories/observability/

If you want to learn more about AutoScaling in EKS:

> https://ec2spotworkshops.com/ec2-auto-scaling-with-multiple-instance-types-and-purchase-options.html

> https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md

Viewing Container Insights metrics: 

> https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-view-metrics.html

23) Difference between fluentbit and fluentd:

> https://docs.fluentbit.io/manual/about/fluentd-and-fluent-bit

> https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-EKS-logs.html#Container-Insights-EKS-logs-performance

Centralized Container Logging with Fluent Bit:

> https://aws.amazon.com/blogs/opensource/centralized-container-logging-fluent-bit/

Fluent Bit for Amazon EKS on AWS Fargate is here:

> https://aws.amazon.com/blogs/containers/fluent-bit-for-amazon-eks-on-aws-fargate-is-here/
----------

1) To see the control plane metrics:

> `kubectl get --raw /metrics`

2) Can we see the nodes and pod metrics by running the following commands?

> `kubectl top nodes`

> `kubectl top pods`

> As you see, they need metric server API server.

3) So we need to install the `metric server` to collect pod and node metrics. The metric server is **not** installed by default and we need to install it ourselves. The following command installs the metric server:

> `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/metrics-server-helm-chart-3.8.2/components.yaml`

4) When you install a metric server, two following API endpoints are exposed, one for pods and one for nodes:

> `kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods`
> `kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes`

5) Now let's see if we can see some metrics about the pods and nodes:

> `kubectl top nodes`

> `kubectl top pods`

------

**Prometheus and Metric server**

Prometheus:

![image](https://user-images.githubusercontent.com/78783675/159297163-b0b820ca-894f-472b-94a7-3638255babf0.png)

Metric server:

https://github.com/feiskyer/kubernetes-handbook/blob/master/en/addons/metrics.md


![image](https://user-images.githubusercontent.com/78783675/159297657-0a0f0901-c173-4798-8bfa-da1b2fc62c52.png)

---------
**Shipping the logs and Metrics to the CloudWatch**

6) To sent the logs and Metrics to the CloudWatch, you need two things:

> 6-1) We need to add a new policy to the worker nodes role. The policy is called the `<<CloudWatchAgentServerPolicy>>` . We should let the worker nodes to have permission to send logs and metrics to the CloudWatch, so you assign it to the worker node's profile.

> 6-2) Installing the agents on the Worker nodes to push the logs and metric to the CloudWatch. For that we need to create two Daemon sets. The DaemonSets are the CloudWatch agent and Fluentd.

> To install the agents, see this path:

> `https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-setup-EKS-quickstart.html `

> Go to section: `Quick Start with the CloudWatch agent and Fluentd`

> Replace the region and cluster name in the following command (bold items):

> curl https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/latest/k8s-deployment-manifest-templates/deployment-mode/daemonset/container-insights-monitoring/quickstart/cwagent-fluentd-quickstart.yaml | sed "s/{{cluster_name}}/**cluster-name**/;s/{{region_name}}/**cluster-region**/" | kubectl apply -f -

> 6-3) The above command creates two DaemonSets, one for the `CloudWatch agent` and the other one the `Fluentd`. Those DaemonSets are created in the `amazon-cloudwatch`  namespace. We can check that by running :

> `kubectl get pod –n amazon-cloudwatch` 

> 6-4) Now if you go to the `CloudWatch` --> click on `ContainerInsight` you can see that the ContainerInsight has been populated. Explore the `performance monitoring`, see how namespace view and pod view and service view looks like 

> 6-5) See the view in map

----------
**CA**

7) How CA finds the associated ASG:

> Auto Discovery:

> https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml#L157


-----
**HPA**

8) HPA needs metric server inputs:

> <img width="701" alt="image" src="https://user-images.githubusercontent.com/78783675/159301661-2fe391a4-2481-412b-b998-daa84c95ddf6.png">

9A) HPA Demo:

> 9A-1) Create a folder in in the Cloud9 server called HPA and create the `hpa.yaml`

> 9A-2) Run:

> `kubectl get all`

> 9A-3) Create a new terminal and run the following command:

> `kubectl run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"`

> 9A-4) Go back to the first terminal and run:

> `kubectl get hpa`

> 9A-5) Show the replica that goes up


**Logs**

10) A bit about logs:

![image](https://user-images.githubusercontent.com/78783675/159359767-9536a34f-7f1b-4c5d-8d67-9eadf5be8bee.png)



# Module 6:

1) Horizontal cluster-proportional-autoscaler container

> https://github.com/kubernetes-sigs/cluster-proportional-autoscaler



# Module 7:

Useful links:
---------

Security groups for pods:

> https://docs.aws.amazon.com/eks/latest/userguide/security-groups-for-pods.html

Design considerations for IP in EKS cluster:

> Elastic network interfaces per instance: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html

Assigning prefixes to Amazon EC2 network interfaces:

> https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-prefix-eni.html

> https://aws.amazon.com/blogs/containers/amazon-vpc-cni-increases-pods-per-node-limits/

Optimize IP addresses usage by pods in your Amazon EKS cluster: 

> https://aws.amazon.com/blogs/containers/optimize-ip-addresses-usage-by-pods-in-your-amazon-eks-cluster/

amazon-vpc-cni-k8s:

> https://github.com/aws/amazon-vpc-cni-k8s

How do I expose the Kubernetes services running on my Amazon EKS cluster?

> https://aws.amazon.com/premiumsupport/knowledge-center/eks-kubernetes-services-cluster/

Application load balancing on Amazon EKS

> https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html

What is Amazon VPC?
> https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html

How do I use multiple CIDR ranges with Amazon EKS?
> https://aws.amazon.com/premiumsupport/knowledge-center/eks-multiple-cidr-ranges/

USING SECONDARY CIDRS WITH EKS:
> https://www.eksworkshop.com/beginner/160_advanced-networking/secondary_cidr/

ExternalName Service use cases:
> When you want to have a service without Selector

> You want to have an external database cluster in production, but in your test environment you use your own databases.

> You want to point your Service to a Service in a different Namespace or on another cluster.

> You are migrating a workload to Kubernetes. While evaluating the approach, you run only a portion of your backends in Kubernetes.


And here are two links to learn more about the ExternalName service (please be aware that using ExternalName service has some considerations that is mentioned in the second link below:

> https://kubernetes.io/docs/concepts/services-networking/service/
> https://kubernetes.io/docs/concepts/services-networking/service/#externalname

Getting started with AWS App Mesh and Amazon EKS:

> https://aws.amazon.com/blogs/containers/getting-started-with-app-mesh-and-eks/

Learning AWS App Mesh:

> https://aws.amazon.com/blogs/compute/learning-aws-app-mesh/

----------
**Service Mesh:**

![image](https://user-images.githubusercontent.com/78783675/159363371-c5a41705-d84e-401f-b9ed-e1faa1c33147.png)


![image](https://user-images.githubusercontent.com/78783675/159363489-132a6b7b-ec68-4a9d-846f-9f25726b6d62.png)


![image](https://user-images.githubusercontent.com/78783675/159363615-d0f79e8d-cc94-465c-815f-a46dfb206a29.png)



![image](https://user-images.githubusercontent.com/78783675/159363932-096dd966-e92d-4ccc-a41f-ba06273c0ecd.png)




# Module 8:

1) Run: 

> `kubectl edit configmap aws-auth -n kube-system -o yaml`

Update the file

2) Run:

> kubectl describe sa  default

> kubectl describe secret <<name of secret>>


# Module 9:

Useful links:
-----

De-mystifying cluster networking for Amazon EKS worker nodes:
> https://aws.amazon.com/blogs/containers/de-mystifying-cluster-networking-for-amazon-eks-worker-nodes/

EKS Control Plane:
> https://aws.github.io/aws-eks-best-practices/reliability/docs/controlplane/

Amazon VPC CNI:
> https://aws.github.io/aws-eks-best-practices/networking/vpc-cni/

EKS | AWS default VPC cni tuning for small networks:
> https://webera.blog/eks-aws-default-vpc-cni-tuning-for-small-networks-a81cbfc48549

eni-max-pods.txt:
> https://github.com/awslabs/amazon-eks-ami/blob/master/files/eni-max-pods.txt

IP addresses per network interface per instance type:
> https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI


Amazon EKS cluster endpoint access control:
> https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html

Container Scanning:
> 3-1) Twistlock:

> https://github.com/twistlock

> 3-2) Aqua:
> https://www.aquasec.com/

How is Bottlerocket different from Amazon Linux?

> https://aws.amazon.com/bottlerocket/faqs/

AWS Secrets Controller PoC: integrating AWS Secrets Manager with Kubernetes:

> https://aws.amazon.com/blogs/containers/aws-secrets-controller-poc/

AWS Secret Sidecar Injector:

> https://github.com/aws-samples/aws-secret-sidecar-injector

How to use AWS Secrets & Configuration Provider with your Kubernetes Secrets Store CSI driver:

> https://aws.amazon.com/blogs/security/how-to-use-aws-secrets-configuration-provider-with-kubernetes-secrets-store-csi-driver/

-------


1) Control Plane and Worker Nodes:

<img width="678" alt="image" src="https://user-images.githubusercontent.com/78783675/159365489-beb3b5c9-1ae4-4cbd-87ec-241d788441ff.png">


# Module 10:
Useful links:
------

Kubernetes change log:

> https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG

Amazon EKS Kubernetes versions
> https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html

Self-managed node updates:

> https://docs.aws.amazon.com/eks/latest/userguide/update-workers.html

Amazon EKS platform versions:

> https://docs.aws.amazon.com/eks/latest/userguide/platform-versions.html





