# Wanderlust: CI/CD pipeline on AWS EKS

A MERN travel blog (React, Node.js, MongoDB, Redis) built, scanned and deployed with Jenkins.

```
GitHub -> Jenkins CI (Trivy scan -> Docker build -> Docker Hub)
       -> Jenkins CD (kubectl) -> Amazon EKS (ap-northeast-3) -> Prometheus + Grafana
```

Application code is from [LondheShubham153/Wanderlust-Mega-Project](https://github.com/LondheShubham153/Wanderlust-Mega-Project) (MIT, see LICENSE).

## My changes
- Rewrote the CI and CD pipelines without a shared library; CD deploys with kubectl
- Custom Jenkins image with Docker CLI, Trivy, AWS CLI and kubectl
- JWT secret moved from the repo to a Kubernetes Secret
- Docker build runs unit tests only (integration tests need MongoDB)
- Simplified manifests; MongoDB uses `emptyDir`, so data is lost if its pod restarts (demo only)

## Setup

### 1. Jenkins (on the EC2 instance)
Use at least 20 GB of disk. Before replacing an existing Jenkins container, confirm its data is in a volume
(`docker inspect <container> --format '{{json .Mounts}}'`) and use that volume name below.
```bash
docker build -t my-jenkins jenkins/
docker run -d --name jenkins --restart unless-stopped -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add $(stat -c %g /var/run/docker.sock) my-jenkins
```

### 2. Let Jenkins reach EKS
Attach an IAM role to the EC2 instance that allows `eks:DescribeCluster`, then from a machine with admin access:
```bash
aws ec2 modify-instance-metadata-options --region ap-northeast-3 --instance-id <ID> --http-put-response-hop-limit 2
aws eks create-access-entry --region ap-northeast-3 --cluster-name wanderlust --principal-arn <ROLE_ARN>
aws eks associate-access-policy --region ap-northeast-3 --cluster-name wanderlust --principal-arn <ROLE_ARN> \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope type=namespace,namespaces=wanderlust
```

### 3. Namespace and secret (once)
```bash
kubectl create namespace wanderlust
kubectl create secret generic wanderlust-secrets -n wanderlust --from-literal=jwt-secret=$(openssl rand -hex 32)
```

### 4. Jenkins jobs
- Credential `dockerhub-cred` (username + access token)
- Configure Extended E-mail Notification and its default recipient
- Pipeline job for CI: script path `Jenkinsfile`
- Pipeline job `Wanderlust-CD`: script path `cd/Jenkinsfile`. Add a String parameter `IMAGE_TAG` in the job settings

### 5. Open the app
Allow TCP 31000 and 31100 from your IP in the node security group. After the first deploy:
```bash
kubectl get nodes -o wide   # note EXTERNAL-IP
kubectl set env deployment/frontend-deployment -n wanderlust VITE_API_PATH=http://<NODE_IP>:31100
```
Open `http://<NODE_IP>:31000`. Optional sample posts:
```bash
kubectl exec -i -n wanderlust deploy/mongo-deployment -- \
  mongoimport --db wanderlust --collection posts --jsonArray < backend/data/sample_posts.json
```

### 6. Monitoring
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

## Cleanup
Delete the EKS node group and cluster, the EC2 instance, and any leftover volumes or load balancers.
