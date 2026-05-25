pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/usr/local/bin:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '/opt/homebrew/bin/docker build -t sakshi-node-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                /opt/homebrew/bin/docker stop sakshi-node-container || true
                /opt/homebrew/bin/docker rm sakshi-node-container || true
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '/opt/homebrew/bin/docker run -d --name sakshi-node-container -p 3000:3000 sakshi-node-app'
            }
        }
    }
}
