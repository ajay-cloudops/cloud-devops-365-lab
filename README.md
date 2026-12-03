# ==================================================
# GLA UNIVERSITY PRACTICAL
# STUDENT: AJAY KUMAR
# ROLL NO: 22515990001
# COURSE: B.TECH CSE 3RD YEAR
# ==================================================


# ==================================================
# PART 1: DOCKER INSTALLATION
# ==================================================

sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user

sudo docker --version
sudo docker run hello-world


# ==================================================
# PART 2: CREATE STUDENT PORTAL (Q2)
# ==================================================

mkdir -p ~/gla-ajay-portal
cd ~/gla-ajay-portal

cat > index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>GLA Student Portal</title>
</head>
<body>
    <h1>Welcome to GLA University</h1>
    <h2>Student Portal</h2>
    <p>Application Build and Release Automation</p>
    <p>Student Name: Ajay Kumar</p>
    <p>Roll Number: 22515990001</p>
    <p>Course: B.Tech CSE 3rd Year</p>
</body>
</html>
EOF

cat > Dockerfile <<'EOF'
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
EOF

cat index.html
cat Dockerfile

sudo docker build -t gla-ajay-portal:latest .

sudo docker images


# ==================================================
# PART 3: DOCKER CONTAINER MANAGEMENT (Q3)
# ==================================================

sudo docker run -d \
--name gla-portal-container \
-p 8080:80 \
gla-ajay-portal:latest

sudo docker ps
sudo docker ps -a

curl http://localhost:8080

sudo docker stop gla-portal-container

sudo docker ps -a

sudo docker rm gla-portal-container

sudo docker ps -a
sudo docker images


# ==================================================
# PART 4: DOCKER CUSTOM NETWORK (Q4)
# ==================================================

sudo docker network create gla-network

sudo docker network ls

sudo docker run -dit \
--name gla-web \
--network gla-network \
nginx:alpine

sudo docker run -dit \
--name gla-client \
--network gla-network \
busybox sh

sudo docker ps

sudo docker network inspect gla-network

sudo docker exec gla-client ping -c 4 gla-web


# ==================================================
# PART 5: JENKINS INSTALLATION
# ==================================================

cat /etc/os-release

sudo dnf install java-21-amazon-corretto fontconfig wget -y

java -version

sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo

sudo rpm --import \
https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key

sudo dnf install jenkins -y

sudo systemctl daemon-reload

sudo systemctl start jenkins

sudo systemctl enable jenkins

sudo systemctl status jenkins

sudo cat /var/lib/jenkins/secrets/initialAdminPassword


# ==================================================
# PART 6: KUBERNETES CLUSTER (Q5)
# ==================================================

# Start Minikube
minikube start --driver=docker

# Cluster information
kubectl cluster-info

# Cluster status
minikube status

# Load Docker image into Minikube
minikube image load gla-ajay-portal:latest

# Create deployment
kubectl create deployment gla-portal-deployment \
--image=gla-ajay-portal:latest

# Use local Docker image
kubectl patch deployment gla-portal-deployment \
--type=json \
-p='[{"op":"replace","path":"/spec/template/spec/containers/0/imagePullPolicy","value":"Never"}]'

# Scale deployment to 2 replicas
kubectl scale deployment gla-portal-deployment --replicas=2

# Verify deployment
kubectl get deployments

# Check pods
kubectl get pods

# Describe first pod
kubectl describe pod \
$(kubectl get pods -o jsonpath='{.items[0].metadata.name}')


# ==================================================
# PART 7: KUBERNETES SERVICE (Q6)
# ==================================================

# Create NodePort service
kubectl expose deployment gla-portal-deployment \
--type=NodePort \
--port=80

# Check services
kubectl get services

# Check NodePort
kubectl get svc gla-portal-deployment

# Get Minikube service URL
minikube service gla-portal-deployment --url

# Test application from EC2
curl http://$(minikube ip):$(kubectl get svc gla-portal-deployment \
-o jsonpath='{.spec.ports[0].nodePort}')


# ==================================================
# PART 8: ACCESS WEBSITE THROUGH EC2 PUBLIC IP
# ==================================================

# Keep this command running in terminal
kubectl port-forward --address 0.0.0.0 \
service/gla-portal-deployment 8081:80

# Open in browser:
# http://YOUR-EC2-PUBLIC-IP:8081

# AWS Security Group:
# Allow TCP port 8081 from your own IP address.


# ==================================================
# PART 9: FINAL VERIFICATION
# ==================================================

sudo docker images
sudo docker ps -a
sudo docker network ls

minikube status
kubectl cluster-info
kubectl get deployments
kubectl get pods
kubectl get services

echo "GLA UNIVERSITY PRACTICAL COMPLETED"
echo "Student: Ajay Kumar"
echo "Roll No: 22515990001"
