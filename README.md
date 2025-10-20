# Simple EKS with ingress

**Prerequisites:**\
Kubectl, Eksctl, AWS CLI \
IAM - I will have admin access for simplicity but better to give least privilege 

**STEPS**:

Preferably when creating Kubernetes cluster, its simpler to create using the below command rather than doing it through AWS → EKS itself. 

The reason being is because it takes care of creating a new VPC with all the necessary subnets, gateways, route tables, and tags automatically. It also creates it with the correct IAM roles for you. It also creates and adds the fargate compute for us

(ensure to change your region) | this can take up to 15 minutes to create so be patient

`eksctl create cluster --name simple-eks --region eu-west-2 --fargate`

If you do come into an error thats similar to this, its because the EKS control plane is busy with background tasks and needs a bit more time to accept new requests. We are just missing the fargate profile

![alt text](images/img-1.png)


wait another 10 minutes then use this command

`eksctl create fargateprofile --cluster simple-eks --region eu-west-2 --name fp-default --namespace default --namespace kube-system`

Now it should be fully created (on EKS on AWS) and you can explore the tabs and see whats been created, under Compute tab you can see the fargate nodes.

![alt text](images/img-2.png)


To use kubectl commands on your terminal we need to update the kubeconfig file so it knows we are talking to the EKS we just created, run this command

`eksctl utils write-kubeconfig --cluster simple-eks --region eu-west-2`

Now lets create a dedicated fargate profile with a specific namespace, this is great practice as it allows you to achieve isolation, security and cost control for your applications. We could have also ran everything on the generic namespace but this is a good practice to follow.

You are ensuring that any containers (pods) deployed into that namespace will run on their own dedicated, on-demand Fargate infrastructure.

This wont apply to this application but if there was a massive spike of traffic of this app, having it in a different namespace removes the potential of other pods created becoming affected. It can also help with security and cost tracking. 

```yaml
eksctl create fargateprofile \
--cluster simple-eks \
--region eu-west-2 \
--name game-app \
--namespace game-2048
```

If you have worked with Kubernetes you will understand that we have manifest files in order to bring our application live. We will be deploying namespace, deployment, service and ingress.

This link has the yaml manifest to all this code and if you go through it and click the link you can understand what is going on in the code.

`kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml`

Once you have ran the command, allow a few minutes and then type in these commands to check if your deployment is running and also if its service has been created.

`kubectl get pods -n game-2048`

`kubectl get svc -n game-2048`

![alt text](images/img-3.png)


Currently, our application is not accessible from the internet. To expose it, we will use the Ingress Controller we will install. The controller will watch for the Ingress resource we created and automatically provision a cloud Load Balancer, giving us a public IP address so users can access the application.

so ingress controller → ingress-2048 → load balancer 

![alt text](images/img-4.png)


Before our Kubernetes cluster can manage AWS resources like a Load Balancer, we need to establish a secure trust relationship between them. First, we'll enable an **OIDC identity provider** for our EKS cluster. This acts as a certificate of authenticity for the cluster. Then, we can create an AWS IAM role that trusts this OIDC provider and grants it the specific permissions needed to create an ALB. This can be done using this command:

`eksctl utils associate-iam-oidc-provider --cluster simple-eks --approve`

Now we need to create the IAM policy to allow the EKS to be able to create the ALB. AWS provides this as the permissions needed to be able for a user to create load balancer

`curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.14.0/docs/install/iam_policy.json`

After running this command, create the policy using this command

`aws iam create-policy \
--policy-name AWSLoadBalancerControllerIAMPolicy \
--policy-document file://iam_policy.json`

Now lets create the role (this role will be attached to the service account of the pod)

`eksctl create iamserviceaccount \
--cluster=<your-cluster-name> \
--namespace=kube-system \
--name=aws-load-balancer-controller \
--role-name AmazonEKSLoadBalancerControllerRole \
--attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
--approve`

Now lets install the ALB controller, to do that we need to use Helm

Helm is a package manager for Kubernetes, an AWS load balancer controller isn’t a simple program, its made up of loads Kubernetes resources to work, such as deployment, service accounts… Helm essentially bundles all this into one **chart.** Lets run below to add the helm repo and then install it:

`helm repo add eks https://aws.github.io/eks-charts`\

`helm repo update eks`

ensure to replace the below with your credentials (you can find vpcId under networking tab)

`helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
--set clusterName=<your-cluster-name> \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=<your-region> \
--set vpcId=<your-vpc-id>`

Now we can check its running using:
`kubectl get deployment -n kube-system aws-load-balancer-controller` 

![alt text](images/img-5.png)


https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html

Now go to your ALB on aws through the EC2 → Load balancers and you should now see the load balancer.

The reason the loadbalancer was created was because:

- **The Controller Saw the `Ingress`:** The AWS Load Balancer Controller, running in your `kube-system` namespace, was watching the Kubernetes API. It saw this new `Ingress` resource appear.
- **The Controller Called the AWS API:** The controller used the IAM permissions we granted it (via the Service Account and OIDC) to make API calls to AWS.
- **AWS Provisioned the ALB:** The controller instructed AWS to create and configure all the necessary components:
    - An **Application Load Balancer**.
    - A **Target Group** that points to your application's pods.
    - A **Listener** that routes incoming traffic (on port 80) to the target group.
- **The Controller Updated the `Ingress` Status:** Once the ALB was created and had a public DNS name, the controller updated your `Ingress` resource in Kubernetes with this address, so you could see where to access your application. 


![alt text](images/img-6.png)


Copy the DNS name and paste it in your browser and now the game should be playable!

![alt text](images/img-7.png)
