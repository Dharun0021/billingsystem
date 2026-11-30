pipeline {
    agent any

    stages {
        stage('1. Check Environment') {
            steps {
                echo 'Starting my first Jenkins Pipeline!'
                sh 'node -v'
                sh 'docker --version'
            }
        }

        stage('2. Build Check') {
            steps {
                echo 'Pipeline test completed successfully!'
            }
        }
    }
}