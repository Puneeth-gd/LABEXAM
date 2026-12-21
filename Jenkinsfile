
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat 'python --version'
                bat 'python first.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Code executed successfully!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline executed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
