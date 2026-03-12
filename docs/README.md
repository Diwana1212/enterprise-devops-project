
# Enterprise AWS DevOps CI/CD Project

Pipeline Architecture

GitHub → AWS CodePipeline → CodeBuild → Docker → ECR → EKS → Kubernetes Deployment

-----------------------------------------------------

STEP 1 — Create GitHub Repository

Create repository:

enterprise-devops-project

-----------------------------------------------------

STEP 2 — Push Code to GitHub

git clone https://github.com/YOUR_USERNAME/enterprise-devops-project.git

cd enterprise-devops-project

Copy all project files

git init
git add .
git commit -m "Initial DevOps project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/enterprise-devops-project.git
git push -u origin main

-----------------------------------------------------

STEP 3 — Configure AWS

aws configure

Enter:

Access Key
Secret Key
Region: ap-south-1

-----------------------------------------------------

STEP 4 — Create ECR Repository

aws ecr create-repository --repository-name devops-app

-----------------------------------------------------

STEP 5 — Build Docker Image

docker build -t devops-app -f docker/Dockerfile .

-----------------------------------------------------

STEP 6 — Login to ECR

ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

-----------------------------------------------------

STEP 7 — Push Docker Image

docker tag devops-app:latest $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/devops-app:latest

docker push $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/devops-app:latest

-----------------------------------------------------

STEP 8 — Create EKS Cluster

eksctl create cluster --name devops-cluster --region ap-south-1

-----------------------------------------------------

STEP 9 — Deploy Application

Edit image in:

k8s/deployment.yaml

Replace:

REPLACE_ECR_IMAGE

Then run:

kubectl apply -f k8s/

kubectl get svc

-----------------------------------------------------

Application will be accessible via LoadBalancer URL.

