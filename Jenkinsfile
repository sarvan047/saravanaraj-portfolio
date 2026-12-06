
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
                    sudo docker build -t saravanarajaws/saravanaraj-portfolio:latest .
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
                        echo "$DOCKER_PASS" | sudo docker login -u "$DOCKER_USER" --password-stdin
                        sudo docker push saravanarajaws/saravanaraj-portfolio:latest
                        sudo docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    sudo docker stop portfolio-container || true
                    sudo docker rm portfolio-container || true
                    sudo docker run -d \
                      --name portfolio-container \
                      -p 8089:80 \
                      saravanarajaws/saravanaraj-portfolio:latest
                '''
            }
        }
    }
}
