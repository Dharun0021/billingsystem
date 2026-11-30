pipeline {
    agent any
    parameters{
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'staging', 'prod'],
            description: 'Select environment to build and deploy'
        )
        booleanParam(
            name: 'PUSH_IMAGE',
            defaultValue: true,
            description: 'Check this box to push image to Docker Hub'
        )
    }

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
        }

        stage('3. Push to Docker Hub') {
            when {
                expression { return params.PUSH_IMAGE == true }
            }
            steps {
                echo '=== Pushing Image to Docker Hub ==='
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:latest
                        docker push ${IMAGE_NAME}:${GIT_COMMIT}
                    '''
                }
            }
        }
        stage('4. Approve Production') {
            when {
                expression { return params.DEPLOY_ENV == 'prod' }
            }
            steps {
                input(
                    message: 'Approve Production Release?',
                    ok: 'Yes, Deploy to Prod'
                )
            }
        }
    }
    post {
        always {
            echo '=== [POST-ALWAYS] Logging out & cleaning unused images ==='
            sh '''
                docker logout || true
                docker image prune -f
            '''
        }
        success {
            echo '=== [POST-SUCCESS] Pipeline completed and pushed to Docker Hub! ==='
        }
        failure {
            echo '=== [POST-FAILURE] Pipeline failed! Please check console logs. ==='
        }
    }
}