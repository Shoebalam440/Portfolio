pipeline {
    agent any

    environment {
        DOCKER_HOST = 'tcp://docker:2376'
        DOCKER_TLS_VERIFY = '1'
        DOCKER_CERT_PATH = '/certs/client'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t shoeb-portfolio:latest .'
            }
        }

        stage('Deploy Portfolio') {
            steps {
                sh '''
                    docker rm -f portfolio || true
                    docker run -d --name portfolio -p 8081:80 shoeb-portfolio:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps --filter name=portfolio'
            }
        }
    }
}