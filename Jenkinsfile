pipeline {
    agent any

    environment {
        DOCKER_HOST = "192.168.152.140"
        APP_NAME = "devops-cicd-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
                checkout scm
            }
        }

        stage('Validate Files') {
            steps {
                echo 'Checking project files...'
                sh '''
                    test -f index.html
                    test -f Dockerfile
                '''
            }
        }

        stage('Copy Files to Docker Server') {
            steps {
                sh '''
                    scp -o StrictHostKeyChecking=accept-new Dockerfile index.html root@$DOCKER_HOST:/tmp/devops-cicd/
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    ssh root@$DOCKER_HOST "cd /tmp/devops-cicd && docker build -t $APP_NAME:latest ."
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    ssh root@$DOCKER_HOST "
                    docker rm -f $APP_NAME 2>/dev/null || true
                    docker run -d --name $APP_NAME -p 8080:80 --restart always $APP_NAME:latest
                    "
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
