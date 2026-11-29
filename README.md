# Krishna’s Three-Tier EKS App

A React task manager with an Express API and MongoDB, deployed on Amazon
EKS in Sydney (`ap-southeast-2`). Terraform manages the VPC, EKS cluster,
worker node groups, IAM roles, Cluster Autoscaler, and AWS Load Balancer
Controller. The application images live in private Amazon ECR repositories.

[Open the deployed app](http://k8s-workshop-mainlb-005911f894-1983732953.ap-southeast-2.elb.amazonaws.com)

## AWS infrastructure

Use AWS CLI v2, Terraform, and `kubectl`. Sign in to the deployment account
and check the caller identity before applying infrastructure.

```sh
export AWS_PROFILE=three-tier-eks
export AWS_REGION=ap-southeast-2
export TF_STATE_BUCKET=krishna-three-tier-eks-state-805892673187-ap-southeast-2
aws sts get-caller-identity

terraform -chdir=terraform init \
  -backend-config="bucket=$TF_STATE_BUCKET" \
  -backend-config="region=$AWS_REGION" \
  -backend-config=use_lockfile=true

# Create the cluster before configuring Kubernetes and Helm resources.
terraform -chdir=terraform apply -target=module.vpc -target=module.eks
terraform -chdir=terraform apply

aws eks update-kubeconfig --name krishna-three-tier-eks --region "$AWS_REGION"
kubectl get nodes
```

If Terraform cannot read an `aws login` profile directly, configure a second
profile with `credential_process` set to
`aws configure export-credentials --profile three-tier-eks --format process`,
then use that profile for Terraform.

## Application

The deployment manifests pin the frontend and backend images to digests in
this account's ECR repositories. To publish a new revision, build both
Dockerfiles for `linux/amd64`, push a new tag to the respective repository,
and update the digest in the manifest. The frontend uses `/api/tasks` on
the same hostname.

```sh
kubectl create namespace workshop
kubectl -n workshop create secret generic mongo-sec \
  --from-literal=username="$MONGO_USERNAME" \
  --from-literal=password="$MONGO_PASSWORD"

kubectl apply -f k8s_manifests/mongo/service.yaml -f k8s_manifests/mongo/deploy.yaml
kubectl apply -f k8s_manifests/backend-service.yaml -f k8s_manifests/backend-deployment.yaml
kubectl apply -f k8s_manifests/frontend-service.yaml -f k8s_manifests/frontend-deployment.yaml
kubectl apply -f k8s_manifests/full_stack_lb.yaml
kubectl -n workshop get ingress mainlb
```

Use the Ingress address to open the app. MongoDB data uses the pod's local
storage and is lost when its pod is replaced.
