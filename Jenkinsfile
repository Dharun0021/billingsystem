pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    environment {
        AWS_REGION    = 'ap-southeast-2'
        ECR_REGISTRY  = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com'
        IMAGE_NAME    = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com/billingsystem'
        APP_SERVER_IP = '3.25.106.252'
        DEPLOY_ENV    = "${env.BRANCH_NAME == 'main' ? 'prod' : 'dev'}"
        APP_PORT      = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
        CONTAINER     = "${env.BRANCH_NAME == 'main' ? 'billing-prod' : 'billing-dev'}"
    }

    stages {
        stage('1. Check Branch & Environment') {
            steps {
                echo "Branch: ${env.BRANCH_NAME} -> Building on Jenkins, Deploying to Remote Server (${APP_SERVER_IP}:${APP_PORT})"
                sh 'node -v && docker --version && aws --version'
            }
        }

        stage('2. Docker Image Build') {
            steps {
                echo "=== [Jenkins Server] Building Docker Image for ${DEPLOY_ENV} ==="
                sh """
                    docker build \
                      --build-arg NEXT_PUBLIC_API_URL=/api \
                      -t ${IMAGE_NAME}:${DEPLOY_ENV}-latest \
                      -t ${IMAGE_NAME}:${GIT_COMMIT} .
                """
            }
        }

        stage('3. Push to AWS ECR') {
            steps {
                echo "=== [Jenkins Server] Pushing ${DEPLOY_ENV}-latest to AWS ECR ==="
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    docker push ${IMAGE_NAME}:${DEPLOY_ENV}-latest
                    docker push ${IMAGE_NAME}:${GIT_COMMIT}
                """
            }
        }

        stage('4. Approve Production') {
            when {
                branch 'main'
            }
            steps {
                input(
                    message: "Approve Production Release to ${APP_SERVER_IP}:3000?",
                    ok: 'Yes, Deploy to Prod'
                )
            }
        }

        stage('5. Deploy to Remote App Server') {
            steps {
                echo "=== [Remote Server ${APP_SERVER_IP}] Pulling from ECR & Deploying ${CONTAINER} ==="
                sshagent(['app-server-ssh-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ubuntu@${APP_SERVER_IP} '
                            aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                            docker pull ${IMAGE_NAME}:${DEPLOY_ENV}-latest
                            docker stop ${CONTAINER} || true
                            docker rm ${CONTAINER} || true
                            docker run -d --name ${CONTAINER} --restart always -p ${APP_PORT}:3000 ${IMAGE_NAME}:${DEPLOY_ENV}-latest
                            docker logout ${ECR_REGISTRY} || true
                            docker image prune -f
                        '
                    """
                }
            }
        }
    }

    post {
        always {
            sh """
                docker logout ${ECR_REGISTRY} || true
                docker image prune -f
            """
        }
        success {
            echo "=== LIVE ON DEDICATED APP SERVER: http://${APP_SERVER_IP}:${APP_PORT} ==="
        }
    }
}