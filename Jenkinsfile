pipeline {

    agent none 

    stages {

        stage('Checkout') {
            agent {
                label 'backend-agent'
            }
            steps {
                git branch: 'main',
                    url: 'https://github.com/SOUNDARARAJAN94/crud-employee.git'
            }
        }

        stage('Backend Build') {
            agent {
                label 'backend-agent'
            }
            steps {
                dir('springboot-backend') {
                    sh '''
                        echo "Building Backend..."
                        chmod +x mvnw
                        ./mvnw clean package -DskipTests
                    '''
                }
            }
        }

        stage('Backend Docker Build') {
            agent {
                label 'backend-agent'
            }
            steps {
                dir('springboot-backend') {
                    sh '''
                        echo "Building Backend Docker Image..."
                        docker build -t employee-backend:latest .
                    '''
                }
            }
        }

        stage('Backend Deploy') {
            agent {
                label 'backend-agent'
            }
            steps {
                sh '''
                    echo "Deploying Backend..."
                    docker rm -f employee-backend || true
                    docker run -d \
                        --name employee-backend \
                        -p 8070:8070 \
                        employee-backend:latest
                    docker ps
                '''
            }
        }

        stage('Frontend Docker Build') {
            agent {
                label 'frontend-agent'
            }
            steps {
                deleteDir()

                git branch: 'main',
                    url: 'https://github.com/SOUNDARARAJAN94/crud-employee.git'

                dir('react-frontend') {
                    sh '''
                        echo "Building Frontend Docker Image..."
                        ls -lh
                        ls -lh Dockerfile
                        docker build -t employee-frontend:latest .
                    '''
                }
            }
        }

        stage('Frontend Deploy') {
            agent {
                label 'frontend-agent'
            }
            steps {
                sh '''
                    echo "Deploying Frontend..."
                    docker rm -f employee-frontend || true
                    docker run -d \
                        --name employee-frontend \
                        -p 3000:3000 \
                        employee-frontend:latest
                    docker ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
