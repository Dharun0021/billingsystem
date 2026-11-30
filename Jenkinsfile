pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'staging', 'prod'],
            description: 'Select target environment'
        )
        booleanParam(
            name: 'PUSH_IMAGE',
            defaultValue: true,
            description: 'Push Docker image to AWS ECR?'
        )
    }

    environment {
        AWS_REGION     = 'ap-southeast-2'
        ECR_REGISTRY   = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com'
        IMAGE_NAME     = '951614974292.dkr.ecr.ap-southeast-2.amazonaws.com/billingsystem'
        CONTAINER_NAME = 'billing-app'
    }

    stages {
        stage('1. Check Environment') {
            steps {
                echo "Target Environment: ${params.DEPLOY_ENV}"
                echo "Building ECR Image: ${IMAGE_NAME}:${GIT_COMMIT}"
                sh 'node -v && docker --version && aws --version'
            }
        }

        stage('2. Docker Image Build') {
            steps {
                echo "=== Building Multi-Stage Docker Image ==="
                sh """
                    docker build \
                      --build-arg NEXT_PUBLIC_API_URL=/api \
                      -t ${IMAGE_NAME}:latest \
                      -t ${IMAGE_NAME}:${GIT_COMMIT} .
                """
            }
        }

        stage('3. Push to AWS ECR') {
            when {
                expression { return params.PUSH_IMAGE == true }
            }
            steps {
                echo '=== Logging into AWS ECR via IAM Role & Pushing Image ==='
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    docker push ${IMAGE_NAME}:latest
                    docker push ${IMAGE_NAME}:${GIT_COMMIT}
                """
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

        stage('5. Deploy Container') {
            steps {
                echo "=== Deploying ${CONTAINER_NAME} to ${params.DEPLOY_ENV} ==="
                sh """
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart always \
                      -p 3000:3000 \
                      ${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        always {
            echo '=== [POST-ALWAYS] Logging out of ECR & cleaning unused images ==='
            sh """
                docker logout ${ECR_REGISTRY} || true
                docker image prune -af
            """
        }
        success {
            echo "=== [POST-SUCCESS] App deployed live at http://54.252.116.55:3000 ==="
        }
        failure {
            echo '=== [POST-FAILURE] Pipeline failed! Check console logs. ==='
        }
    }
}