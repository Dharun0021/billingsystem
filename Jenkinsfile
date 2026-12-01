pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    environment {
        AWS_REGION   = 'ap-southeast-2'
        ECR_REGISTRY = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com'
        IMAGE_NAME   = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com/billingsystem'
        DEPLOY_ENV   = "${env.BRANCH_NAME == 'main' ? 'prod' : 'dev'}"
        APP_PORT     = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
        CONTAINER    = "${env.BRANCH_NAME == 'main' ? 'billing-prod' : 'billing-dev'}"
    }

    stages {
        stage('1. Check Branch & Environment') {
            steps {
                echo "Detected Branch: ${env.BRANCH_NAME} -> Auto-routing to ${DEPLOY_ENV} on Port ${APP_PORT}"
                sh 'node -v && docker --version && aws --version'
            }
        }

        stage('2. Docker Image Build') {
            steps {
                echo "=== Building Docker Image for ${DEPLOY_ENV} ==="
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
                echo "=== Pushing ${DEPLOY_ENV}-latest to AWS ECR ==="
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
                    message: 'Approve Production Release (Port 3000)?',
                    ok: 'Yes, Deploy to Prod'
                )
            }
        }

        stage('5. Deploy Container') {
            steps {
                echo "=== Deploying ${CONTAINER} on Port ${APP_PORT} ==="
                sh """
                    docker stop ${CONTAINER} || true
                    docker rm ${CONTAINER} || true
                    docker run -d \
                      --name ${CONTAINER} \
                      --restart always \
                      -p ${APP_PORT}:3000 \
                      ${IMAGE_NAME}:${DEPLOY_ENV}-latest
                """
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
            echo "=== Deployed ${DEPLOY_ENV} live at http://54.252.116.55:${APP_PORT} ==="
        }
    }
}