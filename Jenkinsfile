
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-nginx:latest .'
            }
        }

        stage('Deploy Nginx Container') {
            steps {
                sh '''
                docker rm -f nginx-container || true

                docker run -d \
                --name nginx-container \
                --restart unless-stopped \
                -p 80:80 \
                jenkins-nginx:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                echo 'Nginx deployment completed successfully!'
            }
        }
    }
}
