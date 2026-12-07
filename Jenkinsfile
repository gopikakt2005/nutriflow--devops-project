pipeline {
    agent any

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
                    sh '''
                        sonar-scanner \
                        -Dsonar.projectKey=nutriflow \
                        -Dsonar.projectName=NutriFlow \
                        -Dsonar.sources=backend,frontend
                    '''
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
    }

    post {
        success {
            echo 'NutriFlow pipeline completed successfully!'
        }
        failure {
            echo 'NutriFlow pipeline failed. Check Console Output.'
        }
    }
}
