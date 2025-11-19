pipeline {
    agent any

    tools {
        nodejs "node-js24" // Replace with the NodeJS tool you configured in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                // Checkout code from the repository configured in the Jenkins job
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                // Install all npm dependencies
                sh 'npm install'
            }
        }

        stage('Build Project') {
            steps {
                // Build the Next.js/React app for production
                sh 'npm run build'
            }
        }
    }

    post {
        success {
            echo 'Go Cart CI build completed successfully!'
        }
        failure {
            echo 'Go Cart CI build failed.'
        }
    }
}
