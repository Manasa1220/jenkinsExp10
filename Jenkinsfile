pipeline {
    agent any
    options {
        skipDefaultCheckout()
    }
    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PATH = "C:\\Users\\Manasagowda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }
    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Application Build and Test') {
            steps {
                bat 'python test.py'
            }
        }
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }
        stage('Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }
    post {
        success {
            echo "Pipeline succeeded!"
        }
    }
}

