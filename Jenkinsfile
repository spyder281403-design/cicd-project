pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-cicd-app:v3 .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f my-cicd-container || true

                    docker run -d \
                    --name my-cicd-container \
                    -p 8081:80 \
                    my-cicd-app:v3
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -I http://localhost:8081'
            }
        }
    }
}
