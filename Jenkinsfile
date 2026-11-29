pipeline {
    agent any

    environment {
        DOCKER = '"C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe"'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/musashaikh16/CI-CD-Pipeline-with-Jenkins-Docker.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '%DOCKER% build -t jenkins-cicd-app .'
            }
        }

        stage('Deploy Container') {
            steps {
                bat '%DOCKER% stop web-app 2>nul || exit 0'
                bat '%DOCKER% rm web-app 2>nul || exit 0'
                bat '%DOCKER% run -d --name web-app -p 8081:80 jenkins-cicd-app'
            }
        }
    }
}
