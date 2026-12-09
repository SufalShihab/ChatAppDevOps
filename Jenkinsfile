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
                // docker compose এর বদলে docker-compose ব্যবহার করা হলো
                sh 'docker compose build'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh 'echo $DOCKER_HUB_CREDS_PSW | docker login -u $DOCKER_HUB_CREDS_USR --password-stdin'
                // docker compose এর বদলে docker-compose ব্যবহার করা হলো
                sh 'docker compose push'
            }
        }
        
                stage('Create .env File') {
            steps {
                // গিটহাবে .env না থাকায় জেনকিনস এখানে একটি ফাইল তৈরি করবে
                sh '''
                echo "PORT=5000" > server/.env
                echo "MONGO_URI=your_mongodb_connection_string" >> server/.env
                echo "JWT_SECRET=your_jwt_secret" >> server/.env
                '''
            }
        }
    }
}