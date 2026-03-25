pipeline {
    agent any

    environment {
        DOCKER_USER = "your_dockerhub_username"
        IMAGE_NAME = "java-app"
        DOCKER_CREDS = 'docker-hub-credentials'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    // Using 'bat' because your previous logs showed you are on Windows
                    bat "docker build -t ${DOCKER_USER}/${IMAGE_NAME}:${env.BUILD_NUMBER} ."
                }
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDS}", passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER_VAR')]) {
                        bat "echo %DOCKER_PASS% | docker login -u %DOCKER_USER_VAR% --password-stdin"
                        bat "docker push ${DOCKER_USER}/${IMAGE_NAME}:${env.BUILD_NUMBER}"
                    }
                }
            }
        }
    }
}
