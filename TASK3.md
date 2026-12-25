# Task 3 — ECS deployment pipeline

The `task-3-ecs` branch contains a Dockerfile for the existing HTML page and a CodeBuild specification that publishes an ECR image and produces `imagedefinitions.json` for ECS.

## Test locally

```sh
docker build -t task3-web .
docker run --rm -p 5000:80 task3-web
```

Open http://localhost:5000/.

## Deploy on AWS

Use an available GitHub AWS CodeConnections connection that can access this repository. The stack uses one Fargate task with a temporary public HTTP endpoint and no load balancer. The service starts with a stock Nginx image. A successful pipeline replaces it with the app from ECR.

Set `VPC_ID`, `PUBLIC_SUBNET_ID`, and `CONNECTION_ARN` to the IDs for your lab environment. The subnet needs an internet gateway route. The stack incurs AWS charges while it runs.

```sh
aws cloudformation deploy --profile cicd-lab --region us-east-1 \
  --stack-name shibi-task3-ecs --template-file task3-stack.yml \
  --capabilities CAPABILITY_IAM --parameter-overrides \
  "Vpc=$VPC_ID" "Subnet=$PUBLIC_SUBNET_ID" "Connection=$CONNECTION_ARN"
```

Check Source, Build, and Deploy in CodePipeline. Then push a change to the watched branch and verify that ECS runs a new task definition with the new ECR image.

## Lab result

GitHub Source succeeded and the initial Fargate task served the stock Nginx page. CodeBuild rejected the build because this account's Linux/Small concurrent build quota in `us-east-1` was zero. The application image and automatic ECS rollout require a positive quota. The Service Quotas code is `L-9D07B6EF`.

## Cleanup

Find the artifact bucket in the stack outputs, empty it, then delete the CloudFormation stack. The stack removes its ECR repository and images on deletion. The pre-existing VPC and GitHub connection are shared inputs.
