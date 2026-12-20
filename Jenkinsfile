pipeline {
    agent any

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
                echo 'GitHub source code checked out successfully!'
            }
        }

        stage('2. Application Build') {
            steps {
                echo 'Application build started...'
                echo 'Application build completed successfully!'
            }
        }

        stage('3. Build & Tag') {
            steps {
                echo 'Preparing application image...'
                echo 'Image tagging completed!'
            }
        }

        stage('4. Push & Deploy') {
            steps {
                echo 'Deployment preparation completed!'
                echo 'Pipeline deployment stage completed!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All pipeline stages completed!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}



