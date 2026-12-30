pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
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

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed! Check Console Output.'
        }
    }
}
