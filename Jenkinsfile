
pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '265183279684'
        ECR_REGISTRY = '265183279684.dkr.ecr.us-east-1.amazonaws.com'
        EKS_CLUSTER = 'nutriflow-cluster-new'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'NutriFlow source code checked out'
            }
        }

        stage('Node Version') {
            steps {
                sh 'node --version'
                sh 'npm --version'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('NutriFlow-SonarQube') {
                    script {
                        def scannerHome = tool(
                            name: 'SonarScanner',
                            type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                        )

                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=nutriflow \
                            -Dsonar.projectName=NutriFlow \
                            -Dsonar.sources=backend,frontend
                        """
                    }
                }
            }
        }

        stage('Backend Docker Build') {
            steps {
                sh 'docker build -t nutriflow-backend:v1 ./backend'
            }
        }

        stage('Frontend Docker Build') {
            steps {
                sh 'docker build -t nutriflow-frontend:v1 ./frontend'
            }
        }

        stage('ECR Login and Push') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin $ECR_REGISTRY

                    docker tag nutriflow-backend:v1 $ECR_REGISTRY/nutriflow-backend:v1
                    docker tag nutriflow-frontend:v1 $ECR_REGISTRY/nutriflow-frontend:v1

                    docker push $ECR_REGISTRY/nutriflow-backend:v1
                    docker push $ECR_REGISTRY/nutriflow-frontend:v1
                '''
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                    --region $AWS_REGION \
                    --name $EKS_CLUSTER

                    kubectl apply -f k8s/

                    kubectl rollout status deployment/nutriflow-backend
                    kubectl rollout status deployment/nutriflow-frontend
                '''
            }
        }
    }

    post {
        success {
            echo 'NutriFlow CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'NutriFlow Pipeline Failed. Check Console Output.'
        }
    }
}

