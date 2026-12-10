

pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '458096529061'
        ECR_REGISTRY = '458096529061.dkr.ecr.us-east-1.amazonaws.com'

        BACKEND_IMAGE = 'nutriflow-backend'
        FRONTEND_IMAGE = 'nutriflow-frontend'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${BACKEND_IMAGE}:v1 \
                    ./backend
                '''
            }
        }

        stage('Build Frontend Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${FRONTEND_IMAGE}:v2 \
                    ./frontend
                '''
            }
        }

        stage('Login to Amazon ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Tag and Push Backend') {
            steps {
                sh '''
                    docker tag ${BACKEND_IMAGE}:v1 \
                    ${ECR_REGISTRY}/${BACKEND_IMAGE}:v1

                    docker push \
                    ${ECR_REGISTRY}/${BACKEND_IMAGE}:v1
                '''
            }
        }

        stage('Tag and Push Frontend') {
            steps {
                sh '''
                    docker tag ${FRONTEND_IMAGE}:v2 \
                    ${ECR_REGISTRY}/${FRONTEND_IMAGE}:v2

                    docker push \
                    ${ECR_REGISTRY}/${FRONTEND_IMAGE}:v2
                '''
            }
        }

        stage('Verify ECR Images') {
            steps {
                sh '''
                    aws ecr describe-images \
                    --repository-name ${BACKEND_IMAGE} \
                    --image-ids imageTag=v1 \
                    --region ${AWS_REGION}

                    aws ecr describe-images \
                    --repository-name ${FRONTEND_IMAGE} \
                    --image-ids imageTag=v2 \
                    --region ${AWS_REGION}
                '''
            }
        }
    }

    post {
        success {
            echo 'NutriFlow Docker images pushed successfully to ECR!'
        }

        failure {
            echo 'NutriFlow pipeline failed. Check the Jenkins console output.'
        }
    }
}

