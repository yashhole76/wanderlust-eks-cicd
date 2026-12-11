pipeline {
    agent any
    options { disableConcurrentBuilds() }
    environment {
        DOCKER_USER = 'yash7689'
        TAG = "${BUILD_NUMBER}"
    }
    stages {
        stage('Trivy filesystem scan') {
            steps {
                // report only: findings do not fail the build
                sh 'trivy fs --scanners vuln,secret --severity HIGH,CRITICAL --exit-code 0 --format table -o trivy-report.txt .'
                archiveArtifacts artifacts: 'trivy-report.txt'
            }
        }
        stage('Docker build') {
            steps {
                sh 'docker build -t $DOCKER_USER/wanderlust-backend:$TAG backend'
                sh 'docker build -t $DOCKER_USER/wanderlust-frontend:$TAG frontend'
            }
        }
        stage('Docker push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo "$P" | docker login -u "$U" --password-stdin'
                    sh 'docker push $DOCKER_USER/wanderlust-backend:$TAG'
                    sh 'docker push $DOCKER_USER/wanderlust-frontend:$TAG'
                }
            }
        }
    }
    post {
        success {
            build job: 'Wanderlust-CD', parameters: [string(name: 'IMAGE_TAG', value: env.TAG)], wait: false
        }
        failure {
            emailext subject: "CI failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: "${env.BUILD_URL}", to: '$DEFAULT_RECIPIENTS'
        }
        always { sh 'docker logout || true' }
    }
}
