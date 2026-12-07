pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'NutriFlow source code checked out'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('NutriFlow-SonarQube') {
                    sh '''
                        sonar-scanner \
                        -Dsonar.projectKey=nutriflow \
                        -Dsonar.sources=backend,frontend
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t nutriflow-backend:v1 ./backend
                    docker build -t nutriflow-frontend:v1 ./frontend
                '''
            }
        }
    }
}
