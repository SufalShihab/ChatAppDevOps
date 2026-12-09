pipeline {
    agent any

    environment {
        DOCKER_HUB_CREDS = credentials('docker-hub-creds')
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/SufalShihab/ChatAppDevOps.git' // আপনার রিপো লিংক দিন
            }
        }

        stage('Build Docker Images') {
            steps {
                // docker compose build চালানো
                sh 'docker compose build'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // ডকার হাবে লগইন করা এবং ইমেজ পুশ করা
                sh 'echo $DOCKER_HUB_CREDS_PSW | docker login -u $DOCKER_HUB_CREDS_USR --password-stdin'
                sh 'docker compose push'
            }
        }
    }
}