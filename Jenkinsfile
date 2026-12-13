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

        stage('Deploy to Kubernetes') {
            steps {
                // ১. কুবারনেটিস ফাইল অ্যাপ্লাই করা
                sh 'kubectl apply -f k8s/chat-app.yaml'
                
                // ২. নতুন ইমেজ দিয়ে ডিপ্লয়মেন্ট রোলিং রিস্টার্ট করা
                sh 'kubectl rollout restart deployment/server-deployment'
                sh 'kubectl rollout restart deployment/client-deployment'
                
                // ৩. ডিপ্লয়মেন্ট সফল হয়েছে কিনা তা নিশ্চিত করা
                sh 'kubectl rollout status deployment/server-deployment'
                sh 'kubectl rollout status deployment/client-deployment'
            }
        }
        
    }

}