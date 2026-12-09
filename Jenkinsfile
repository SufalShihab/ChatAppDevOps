pipeline {
    agent any

    environment {
        DOCKER_HUB_CREDS = credentials('docker-hub-creds')
    }


        stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/SufalShihab/ChatAppDevOps.git'
            }
        }

        // 👇 এই স্টেজটি Build এর আগে রাখুন
        stage('Create .env File') {
            steps {
                sh '''
                mkdir -p server
                echo "PORT=5000" > server/.env
                echo "MONGO_URI=mongodb://mongo:27017/chat-app" >> server/.env
                echo "JWT_SECRET=dummysecret" >> server/.env
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh 'echo $DOCKER_HUB_CREDS_PSW | docker login -u $DOCKER_HUB_CREDS_USR --password-stdin'
                sh 'docker compose push'
            }
        }
    }

}