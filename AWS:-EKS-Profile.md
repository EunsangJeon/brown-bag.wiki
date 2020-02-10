Hello Nick,

Thank you for contacting AWS Premium Support. I'm Suhas and I'll be assisting you today. As I understand, you are attempting to deploy Kubernets Dashboard but the pods are in pending state within your EKS Fargate Cluster.

Looking at the screenshot you provided, it appears that the Pods are waiting to be scheduled on a Fargate Node. Based on the steps that you followed, you created an EKS Fargate cluster using "--fargate" flag. This essentially creates a Fargate profile for kube-system and Default namespaces. Looking at the Kubernetes Dashboad manifests[1], it creates a separate namespace: "kubernetes-dashboard" and creates all the Dashboard related resources within that namespace. If pods are going to be launched within namespaces other than "Default" and "kube-system", a separate Fargate profile should exist for that namespace as well. 

Based on the documentation [2], I followed the below steps to create a Fargate Profile for kubernetes-dashboard namespace and I was able to get it working. For you convenience, I have substituted the values of your environment in the below block. Please double check to make sure it's accurate if you are following the below Bash steps:

# Initilize vars
clusterName="eunsang-test-fargate"
namespace="kubernetes-dashboard"
fargateProfileName="kube_dashboard_profile"

# Create a trust relationship
$cat >> /tmp/trust-relationship.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "Service": "eks-fargate-pods.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create an IAM role that uses that trust relationship with the following AWS CLI command.
$aws iam create-role --role-name AmazonEKSFargatePodExecutionRole --assume-role-policy-document file:///tmp/trust-relationship.json

# Attach the AmazonEKSFargatePodExecutionRolePolicy to your new role with the following command.
$aws iam attach-role-policy --role-name AmazonEKSFargatePodExecutionRole --policy-arn arn:aws:iam::aws:policy/AmazonEKSFargatePodExecutionRolePolicy

# Get podExecutionRole ARN
$podExecutionRoleArn=$(aws iam get-role --role-name AmazonEKSFargatePodExecutionRole | jq .Role.Arn )
$echo $podExecutionRoleArn

$cat >> /tmp/fargate_profile.json <<EOF
{
    "fargateProfileName": "${fargateProfileName}",
    "clusterName": "${clusterName}",
    "podExecutionRoleArn": ${podExecutionRoleArn},
    "subnets": [
      "subnet-0ced1d43626d22441",
      "subnet-0f9d09934d0c81aab"
    ],

    "selectors": [
        {
            "namespace": "${namespace}"
        }
    ]
}
EOF

# Create the profile
$aws eks create-fargate-profile --cli-input-json file:///tmp/fargate_profile.json

# Check the fargate profile status
$watch aws eks describe-fargate-profile --cluster-name ${clusterName} --fargate-profile-name ${fargateProfileName}

Once the Fargate profile creation is successful, you can attempt to re-deploy kubernetes-dashboard. 

Note: If you are attempting to create a LoadBalancer to server the Kubernetes Dashboard, once it's up and running, please follow [3] to setup an ALB Ingress Controller on Fargate.

If the above solution does not help, please run the below commands to provide logs to aid me in additional troubleshooting:
$kubectl logs <dashboard-metrics-scraper_pod> -n kubernetes-dashboard
$kubectl describe po <dashboard-metrics-scraper_pod> -n kubernetes-dashboard
$kubectl logs <kubernetes-dashboard_pod> -n kubernetes-dashboard
$kubectl describe po <kubernetes-dashboard-pod> -n kubernetes-dashboard
$kubectl get events --all-namespaces

Please let me know if you need any additional information or have further questions. We value your feedback, please take a moment to share your experience. This will help us to continue improving our support. You can rate your experience at the bottom of this correspondence.

References:
[1] https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta4/aio/deploy/recommended.yaml 
[2] https://docs.aws.amazon.com/eks/latest/userguide/fargate-profile.html#w243aac17c25c19b5b1 
[3] https://aws.amazon.com/blogs/containers/using-alb-ingress-controller-with-amazon-eks-on-fargate/ 

Your feedback is important to us, please share your experience by rating this response. You will find a link to the AWS Support Center at the end of this correspondence to rate us.

Best regards,

Suhas B.
Amazon Web Services