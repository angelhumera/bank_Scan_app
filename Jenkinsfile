pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = 'humera123'  // Jenkins credential ID
        IMAGE_NAME = 'humerdoc/bankapp'      // Docker Hub repo
        IMAGE_TAG = 'v1'
    }

    stages {
        stage('Clone Git') {
            steps {
                git branch: 'main', url: 'https://github.com/angelhumera/bank_Scan_app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t $IMAGE_NAME:$IMAGE_TAG ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "$DOCKERHUB_CREDENTIALS", usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo $PASS | docker login -u $USER --password-stdin"
                    sh "docker push $IMAGE_NAME:$IMAGE_TAG"
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    sh "docker stop bankapp || true"
                    sh "docker rm bankapp || true"
                    sh "docker run -d -p 8081:5000 --name bankapp $IMAGE_NAME:$IMAGE_TAG"
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline finished!"
        }
    }
}

