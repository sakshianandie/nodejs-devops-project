pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:/opt/homebrew/bin:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sakshi-node-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop sakshi-node-container || true
                docker rm sakshi-node-container || true
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d --name sakshi-node-container -p 3000:3000 sakshi-node-app'
            }
        }
    }
}
