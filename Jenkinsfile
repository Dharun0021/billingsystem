pipeline {
    agent any

    environment {
        IMAGE_NAME = 'dharunk021/billingsytem'
    }

    stages {
        stage('1. Check Environment') {
            steps {
                echo "Building image: ${IMAGE_NAME}:${GIT_COMMIT}"
                sh 'node -v'
                sh 'docker --version'
            }
        }

        stage('2. Docker Image Build') {
            steps {
                echo '=== Building Multi-Stage Docker Image ==='
                sh """
                    docker build \
                      --build-arg NEXT_PUBLIC_API_URL=/api \
                      -t ${IMAGE_NAME}:latest \
                      -t ${IMAGE_NAME}:${GIT_COMMIT} .
                """
            }
            stage('3. Push to Docker Hub') {
                steps {
                    echo '=== Pushing Image to Docker Hub ==='
                    sh '''
                    echo "$DOCKER_CRED_PSW" | docker login -u "$DOCKER_CRED_USR" --password-stdin
                    docker push ${IMAGE_NAME}:latest
                    docker push ${IMAGE_NAME}:${GIT_COMMIT}
                '''
                }
            }
        }
    }
}
