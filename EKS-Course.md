Welcome to the EKS_course wiki!

# Module 1:
1) [12 Factor](12factor.net)


2) **Static Provisioning:**

<img width="739" alt="image" src="https://user-images.githubusercontent.com/78783675/159196127-fd2678d9-f2b8-4e99-95a6-bd384b2bd2bd.png">


3) **Pod to Node Affinity**

<img width="834" alt="image" src="https://user-images.githubusercontent.com/78783675/159197239-f06ae4b8-31dc-4338-b240-eb0b3f18cbe4.png">

4) **Pod to Pod (affinity and anti-affinity)**

<img width="834" alt="image" src="https://user-images.githubusercontent.com/78783675/159197340-04215bc2-1e96-4a18-9c49-452a516cdf4c.png">

5) [Raft](https://github.com/etcd-io/etcd/tree/master/raft)

# Module 2:

1) [EKS Best Practices](https://aws.github.io/aws-eks-best-practices/reliability/docs/)

2) [Open Source at AWS](https://aws.github.io/)

3) **EKS Interfaces**

<img width="1022" alt="image" src="https://user-images.githubusercontent.com/78783675/159197787-ddd36791-e751-4499-8601-4cc7daa4864b.png">

4) [Amazon EKS optimized Amazon Linux AMI versions](https://docs.aws.amazon.com/eks/latest/userguide/eks-linux-ami-versions.html)

5) [Admission Controllers](https://kubernetes.io/blog/2019/03/21/a-guide-to-kubernetes-admission-controllers/)

# Module 3:

1) [eksctl](https://eksctl.io/)

2) Creating a docker image on the Cloud9 server:
2-1: Create m3 folder
2-2: cd m3
2-3: Copy files into m3 folder
2-4: What is inside each file?
2-5: docker images
2-6: docker build -t myapp .
2-7: docker images
2-8: docker run  - - name container1 -dp 8080:80 myapp
2-9: preview

3) Installing the tools on the Cloud9 server:

3-1: 

`curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`

`unzip awscliv2.zip`

`sudo ./aws/install`

3-2:

`aws  —version`

3-3: Checking the Cloud9 instance role:


`aws sts get-caller-identity `

3-4: Assign "Cloud9-wks" to the Cloud9 server (it has full admin access)

3-5: 

`aws sts get-caller-identity`

3-6:
In the cloud9 page —> settings (on the right side)—> AWS Setting—> Credentials—> disable AWS managed temporary credentials

3-7: install kubectl 

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

`chmod +x kubectl`

`sudo mv kubectl /usr/local/bin`

`kubectl version  -short`

3-8: Showing the roles in IAM:

`EKSClusterCreator`

`EKSClusterRole `

3-9: We need to create a VPC for our cluster. I use the instruction in this link:
[VPC link](https://docs.aws.amazon.com/eks/latest/userguide/create-public-private-vpc.html)
(https://docs.aws.amazon.com/eks/latest/userguide/create-public-private-vpc.html)

We use **Public and private subnets** —> there is a cloud formation template provided by the EKS team in that section

Use Cloudformation to build that VPC

3-10: See how the VPC looks like (NAT instances, public subnets, private subnets)

3-11: Creating Control Plane

(in a different browser)-->  switch role

Switch role to `EKSClusterCreator`

Create EKS cluster: Name —> MyCluster

Role: this is the Role that the EKS will use to use your account—> Select EKSClusterRole

`Secret Encryption`—> If we want to use Envelop encryption, we use this feature 

In the `VPC`, we select the VPC that we have created before and in the subnet—> this is not about worker node subnets, this is about the subnets that Control Plane will put its ENI on them, we keep them all subnets for now

`Security Group`:—> that is about the SG that we put for the worker nodes—> for now we leave that out 

`For endpoint`—> select: public and private —>(See the advanced setting for security group)

`Logging`—> all Disabled for now —> we enable them later

Click on `Create`

3-12: After the cluster is created we see the following information:

`API server endpoint`

`Certificate Authority `

Both of them are available to you through console when you the EKS control plane is created 

4: Updating the KubeConfig file on the Cloud9 server:

4-1: At this point there is no API server configuration:

`kubectl version --short `

4-2: Run:
 `aws eks help`

we want to use _update-kubeconfig_


4-3: Run:

 `aws eks list-clusters`

so through aws cli  I can see the cluster from this workstation… that is a good sign

4-4: Now we want to look into the kube config and we do that by going to home directory:

`cd ~`
`ls -al`

4-5: The following command creates the file for you:

`aws eks update-kubeconfig  —-name MyCluster`


After above command a new folder .kube has been created and inside that we have the config file

4-6:  In the file, the context that is the ARN of the cluster has been added. If you `cat` the config file you see the certificate-authority-data: and server IP exactly the way they are in the console

4-7: Not let’s run a command:

`kubectl get nodes`

We get login error. Why? 

The issue is the role that we are running these commands now:

4-8: Run:

`aws sts get-caller-identity`

You see that this is not the role that we created the cluster with it. EKS does not know Cloud9-wks role, it only knows "EKSClusterCreator”

4-9: Let’s change the role of the Cloud9 server to the **EKSClusterCreator** and run the `kubectl get nodes` again

We get no resource since we do not have a worker node and that is fine.

4-10: Run:

 `kubectl api-resources` 

to see all the valid object types

5: Creating Worker Nodes

5-1: Go to EKS in console —> select the `cluster`—> select `Configuration`—>select `Compute`—> `Add NodeGroup`

`Name: MyEKSClusterNodeGroup1`

Select role: `MyEKSClusterNodeRole`

`Next`

`2,6,2—> min, max, desire`

Next step --> where the worker nodes will be located on —> best practice is to put the worker nodes in the private subnet(remove all the subnets and add the Private subnets)

`Create`

5-2: Now in the Cloud9 CLI:

`Kubectl get nodes`

Go to each EC2 instance of node, click on networking tab —> show there are many IPs assigned to the node

# Module 4:

[OCI Image Spec]( oci-image-spec.-v1.0.1.pdf - GitHubhttps://github.com › image-spec › releases › download › o...)
