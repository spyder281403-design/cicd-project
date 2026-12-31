pipeline {
agent any

environment {
    IMAGE_NAME = 'my-cicd-app'
    CONTAINER_NAME = 'cicd-project'
    HOST_PORT = '8081'
    PREVIOUS_IMAGE = 'my-cicd-app:stable'
    NEW_IMAGE = "my-cicd-app:${BUILD_NUMBER}"
}

stages {

    stage('Checkout') {
        steps {
            git branch: 'main',
            url: 'https://github.com/spyder281403-design/cicd-project.git'
        }
    }

    stage('Build') {
        steps {
            sh 'docker build -f dockerfile -t ${NEW_IMAGE} .'
        }
    }

    stage('Save Previous Version') {
        steps {
            sh '''
                if docker image inspect ${IMAGE_NAME}:stable >/dev/null 2>&1; then
                    docker tag ${IMAGE_NAME}:stable ${PREVIOUS_IMAGE}
                fi
            '''
        }
    }

    stage('Deploy') {
        steps {
            sh '''
                docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                docker run -d \
                --name ${CONTAINER_NAME} \
                -p ${HOST_PORT}:80 \
                --restart unless-stopped \
                ${NEW_IMAGE}
            '''
        }
    }

    stage('Health Check') {
        steps {
            sh '''
                sleep 5
                curl -f http://localhost:${HOST_PORT}/
            '''
        }
    }

}

post {
    failure {
        sh '''
            echo "Deployment failed. Starting rollback..."

            docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

            if docker image inspect ${PREVIOUS_IMAGE} >/dev/null 2>&1; then
                docker run -d \
                --name ${CONTAINER_NAME} \
                -p ${HOST_PORT}:80 \
                --restart unless-stopped \
                ${PREVIOUS_IMAGE}
            fi
        '''
    }

    success {
        sh '''
            docker tag ${NEW_IMAGE} ${IMAGE_NAME}:stable
            echo "Deployment successful"
        '''
    }
}

}
