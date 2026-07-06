pipeline {
    agent any

    environment {
        IMAGE_NAME = "devops-jenkins-website"
        CONTAINER_NAME = "devops-website"
        APP_PORT = "8082"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build -t $IMAGE_NAME:latest .
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying application container...'
                sh '''
                    docker rm -f $CONTAINER_NAME || true
                    docker run -d --name $CONTAINER_NAME -p $APP_PORT:80 $IMAGE_NAME:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking running containers...'
                sh '''
                    docker ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully. Application deployed.'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
