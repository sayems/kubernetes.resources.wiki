In this tutorial, I will walk you through how to set up an EKS cluster.



&nbsp;



Table of contents
--
- [Before you start](#before-you-start)
- [Creating an EKS policy](#creating-an-eks-policy)
- [Creating an EKS role](#creating-an-eks-role)
- [Create an IAM User](#create-an-iam-user)
- [Creating a VPC for EKS](#creating-a-vpc-for-eks)
- [Creating the EKS cluster](#creating-the-eks-cluster)
- [Launching Kubernetes worker nodes](#launching-kubernetes-worker-nodes)
- [Installing a demo app on Kubernetes](#installing-a-demo-app-on-kubernetes)
- [Additional Resources](#additional-resources)





&nbsp;

Before you start
--
You will need to make sure you have the following components installed and set up before you start with Amazon EKS:

- [AWS CLI](https://aws.amazon.com/cli/) is a tool to manage AWS services.
- [Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) is for communicating with the Kubernetes cluster API server.
- [AWS IAM Authenticator](https://docs.aws.amazon.com/eks/latest/userguide/install-aws-iam-authenticator.html)  allow IAM authentication with the Kubernetes cluster.  

&nbsp;

### Installing Tools

The best way to get started on a macOS is to use [Homebrew](https://brew.sh/). If you already have [Homebrew](https://brew.sh/) installed, you can install ```awscli ```, ```kubectl```, and ```aws-iam-authenticator``` by running the following command
```
brew install awscli && brew install kubectl && brew install aws-iam-authenticator
```

If you don't already have Homebrew installed, I would strongly recommend that you install it! It's incredibly useful program for installing software dependencies like ```OpenSSL```, ```MySQL```, ```Postgres```, ```Redis```, ```SQLite```, and more.

&nbsp;

#### Configure the AWS CLI

After the AWS CLI has been installed, you’ll need to configure it with your Access Keys, Secrete Keys, regions and outputs. You can start this process by running AWS Configure.
```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

#### Verify ```awscli``` is properly installed.
```
aws sts get-caller-identity
```

#### Verify ```kubectl``` is properly installed.
```
$ kubectl version -o yaml                                                                       

clientVersion:
  buildDate: "2019-03-01T23:36:43Z"
  compiler: gc
  gitCommit: c27b913fddd1a6c480c229191a087698aa92f0b1
  gitTreeState: clean
  gitVersion: v1.13.4
  goVersion: go1.12
  major: "1"
  minor: "13"
  platform: darwin/amd64
```

#### Verify ```aws-iam-authenticator``` is properly installed.
```
$ aws-iam-authenticator help
```



[top](#table-of-contents)
&nbsp;



Creating an EKS policy
--

Now that the tools are setup, we need to set up a new IAM policy for EKS service.

Open the [IAM console](https://console.aws.amazon.com/iam/), select **```Policies```** on the left 


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-policy-1.png "Logo Title Text 1")

Now click on the **```Create policy```** button at the top of the page.


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-policy-2.png "Logo Title Text 1")



From the **```Create policy```** menu, select **```JSON```** and then copy and paste the code below. 


```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "eks:*"
            ],
            "Resource": "*"
        }
    ]
}
```

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-policy-3.png "Logo Title Text 1")


Now click on ```Review policy```and name it **```AdminEKSPolicy```**


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-policy-4.png "Logo Title Text 1")



We also need CloudFormation access which we can call **```AdminCloudFormationPolicy```**
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
```

[top](#table-of-contents)
&nbsp;


### Creating an EKS role

Now we need to set up a new IAM role for EKS service.

Open the [IAM console](https://console.aws.amazon.com/iam/), select **```Roles```** on the left 

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-1.png "Logo Title Text 1")


Now click the **```Create Role```** button at the top of the page.


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-2.png "Logo Title Text 1")


From the list of AWS services, select **```EKS```** and then **```Next: Permissions```** at the bottom of the page.


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-3.png "Logo Title Text 1")

We can use the pre-defined EKS role "model" for this role


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-4.png "Logo Title Text 1")


We will call **```AdminEKSRole```** and then **```Create role```** at the bottom of the page.


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-5.png "Logo Title Text 1")


Be sure to note the Role ARN, you will need it when creating the Kubernetes cluster in the steps below.

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-roles-6.png "Logo Title Text 1")


[top](#table-of-contents)
&nbsp;


Create an IAM User
--
We can add policy to our existing users, but it's best to create a separate user for EKS. We will create
two users, a **```ClusterAdmin```** and **```ClusterUser```**.


**```ClusterAdmin```**:
- **```ClusterAdmin```** with the following policies:
  - AdminEKSPolicy
  - AdminCloudFormationPolicy
  - AmazonEKSServicePolicy 
  - AmazonEKSClusterPolicy 
  
  
Open the [IAM console](https://console.aws.amazon.com/iam/), select **```Users```** on the left 


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-admin-user-1.png "Logo Title Text 1")
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-admin-user-2.png "Logo Title Text 1")
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-admin-user-3.png "Logo Title Text 1")


**```ClusterUser```**:
- **```ClusterUser```**
  - no IAM policies
  - k8s admin "system:master" group
  
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-user-4.png "Logo Title Text 1")
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-user-5.png "Logo Title Text 1")
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-user-6.png "Logo Title Text 1")




[top](#table-of-contents)
&nbsp;



Creating a VPC for EKS
--

Next, we’re going to create a separate VPC for our EKS cluster. To do this, we’re going to use a CloudFormation template that contains all the necessary EKS-specific ingredients for setting up the VPC.

Open up [CloudFormation](https://console.aws.amazon.com/cloudformation), and click the Create new stack button.


On the [**Select template**](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html) page, enter the URL of the CloudFormation YAML in the relevant section:
```
https://amazon-eks.s3-us-west-2.amazonaws.com/cloudformation/2019-02-11/amazon-eks-vpc-sample.yaml
```

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-vpc-1.png "Logo Title Text 1")

Click Next.

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-vpc-2.png "Logo Title Text 1")


Give the VPC a name, leave the default network configurations as-is, and click **Next**.


On the Options page, you can leave the default options untouched and then click **Next**.

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-vpc-3.png "Logo Title Text 1")


On the Review page, simply hit the **Create** button to create the VPC.

CloudFormation will begin to create the VPC. Once done, be sure to note the various values created — SecurityGroups, VpcId and SubnetIds. You will need these in subsequent steps. You can see these under the Outputs tab of the CloudFormation stack:

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-vpc-4.png "Logo Title Text 1")

[top](#table-of-contents)
&nbsp;



Creating the EKS cluster
--

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-1.png "Logo Title Text 1")
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-2.png "Logo Title Text 1")

Now open the Clusters page in the [EKS Console](https://console.aws.amazon.com/eks/):
 
![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-cluster-3.png "Logo Title Text 1")

Once the status changes to “ACTIVE”, we can proceed with updating our kubeconfig file with the information on the new cluster so kubectl can communicate with it.


To do this, we will use the AWS CLI update-kubeconfig command (be sure to replace the region and cluster name to fit your configurations):
```
aws eks update-kubeconfig --name Selenium
```

We can now test our configurations using the kubectl get svc command:
```
kubectl get svc
 
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.100.0.1   <none>        443/TCP   2m
```

[top](#table-of-contents)
&nbsp;



Launching Kubernetes worker nodes
--

Now that we’ve set up our cluster and VPC networking, we can now launch Kubernetes worker nodes. To do this, we will again use a CloudFormation template.

Open CloudFormation, click **```Create Stack```**, and this time use the following template URL:

```
https://amazon-eks.s3-us-west-2.amazonaws.com/cloudformation/2019-02-11/amazon-eks-nodegroup.yaml
```

For more information visit [Launching Amazon EKS Worker Nodes](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html)


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-worker-node-1.png "Logo Title Text 1")

Clicking **Next**, name your stack, and in the EKS Cluster section enter the following details:

- **ClusterName** – the name of your Kubernetes cluster (e.g. demo)
- **ClusterControlPlaneSecurityGroup** – the same security group you used for creating the cluster in previous step.
- **NodeGroupName** – a name for your node group.
- **NodeAutoScalingGroupMinSize** – leave as-is. The minimum number of nodes that your worker node Auto Scaling group can scale to.
- **NodeAutoScalingGroupDesiredCapacity** – leave as-is. The desired number of nodes to scale to when your stack is created.
- **NodeAutoScalingGroupMaxSize** – leave as-is. The maximum number of nodes that your worker node Auto Scaling group can scale out to.
- **NodeInstanceType** – leave as-is. The instance type used for the worker nodes.
- **NodeImageId** – the Amazon EKS worker node AMI ID for the region you’re using. For us-east-1, for example: ami-0c5b63ec54dd3fc38
- **KeyName** – the name of an Amazon EC2 SSH key pair for connecting with the worker nodes once they launch.
- **BootstrapArguments** – leave empty. This field can be used to pass optional arguments to the worker nodes bootstrap script.
- **VpcId** – enter the ID of the VPC you created in Step 2 above.
- **Subnets** – select the three subnets you created in Step 2 above.

![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-worker-node-2.png "Logo Title Text 1")


Proceed to the Review page, select the check-box at the bottom of the page acknowledging that the stack might create IAM resources, and click **Create**.

CloudFormation creates the worker nodes with the VPC settings we entered — three new EC2 instances are created using the

As before, once the stack is created, open Outputs tab:


![alt text](https://github.com/sayems/kubernetes.resources/blob/master/images/eks/eks-worker-node-3.png "Logo Title Text 1")



#### [To enable worker nodes to join your cluster](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html)

Download, edit, and apply the AWS IAM Authenticator configuration map.

```
curl -O https://amazon-eks.s3-us-west-2.amazonaws.com/cloudformation/2019-02-11/aws-auth-cm.yaml
```

Open the file and replace the rolearn with the ARN of the NodeInstanceRole created above:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: <ARN of instance role>
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
```
Save the file and apply the configuration:

```
kubectl apply -f aws-auth-cm.yaml
```
You should see the following output:
```
configmap/aws-auth created
```

Use kubectl to check on the status of your worker nodes:
```
kubectl get nodes --watch
 
NAME                              STATUS     ROLES     AGE         VERSION
ip-192-168-245-194.ec2.internal   Ready     <none>    <invalid>   v1.11.5
ip-192-168-99-231.ec2.internal    Ready     <none>    <invalid>   v1.11.5
ip-192-168-140-20.ec2.internal    Ready     <none>    <invalid>   v1.11.5
```


[top](#table-of-contents)
&nbsp;



Installing a demo app on Kubernetes
--






[top](#table-of-contents)
&nbsp;



Additional Resources
--
- [Amazon EKS Workshop](https://eksworkshop.com/)


[top](#table-of-contents)
&nbsp;
