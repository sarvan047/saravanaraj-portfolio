
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sarvan047/saravanaraj-portfolio.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t saravanarajaws/saravanaraj-portfolio:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push saravanarajaws/saravanaraj-portfolio:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop portfolio-container || true
                    docker rm portfolio-container || true
                    docker run -d \
                      --name portfolio-container \
                      -p 8089:80 \
                      saravanarajaws/saravanaraj-portfolio:latest
                '''
               
        stage('Health Check') {
            steps {
                sh '''
                    echo "Checking Portfolio Website..."
                    sleep 5
                    curl --fail --silent --show-error http://localhost:8089
                    echo "Portfolio Website is Healthy!"
                '''
            }
        }
 
            }
        }
    }
}
