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
                bat 'docker build -t jenkins-cicd-app .'
            }
        }

        stage('Deploy Container') {
            steps {
                bat 'docker stop web-app 2>nul || exit 0'
                bat 'docker rm web-app 2>nul || exit 0'
                bat 'docker run -d --name web-app -p 8081:80 jenkins-cicd-app'
            }
        }
    }
}
