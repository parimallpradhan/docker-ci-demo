pipeline {

    agent any

    environment {
        IMAGE_NAME = "cicd-demo:v1"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading Source Code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image'

                sh '''
                docker build \
                -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker images'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                docker rm -f app || true
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker run -d \
                --name app \
                -p 3000:3000 \
                $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }
}
