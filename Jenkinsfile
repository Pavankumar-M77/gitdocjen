stage('Build Docker Image') {
    steps {
        script {
            // Use 'bat' instead of 'sh' for Windows
            bat "docker build -t ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} ."
            bat "docker tag ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_USER}/${IMAGE_NAME}:latest"
        }
    }
}

stage('Push to Docker Hub') {
    steps {
        script {
            withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDS}", passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER_VAR')]) {
                // Use 'bat' and note that Windows uses %VAR% or delayed expansion, 
                // but Jenkins variables still work with ${}
                bat "echo %DOCKER_PASS% | docker login -u %DOCKER_USER_VAR% --password-stdin"
                bat "docker push ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                bat "docker push ${DOCKER_USER}/${IMAGE_NAME}:latest"
            }
        }
    }
}
