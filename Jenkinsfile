pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/musashaikh16/CI-CD-Pipeline-with-Jenkins-Docker.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-cicd-app .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker stop web-app || true'
                sh 'docker rm web-app || true'
                sh 'docker run -d --name web-app -p 8081:80 jenkins-cicd-app'
            }
        }
    }
}
