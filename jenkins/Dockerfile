FROM jenkins/jenkins:lts-jdk21
USER root
COPY --from=docker:29-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=aquasec/trivy:0.76.2 /usr/local/bin/trivy /usr/local/bin/trivy
RUN apt-get update && apt-get install -y unzip curl && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o /tmp/aws.zip \
 && unzip -q /tmp/aws.zip -d /tmp && /tmp/aws/install && rm -rf /tmp/aws /tmp/aws.zip
RUN V=$(curl -fsSL https://dl.k8s.io/release/stable-1.36.txt) \
 && curl -fsSL -o /usr/local/bin/kubectl https://dl.k8s.io/release/$V/bin/linux/amd64/kubectl \
 && chmod +x /usr/local/bin/kubectl
USER jenkins
