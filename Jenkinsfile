pipeline {
    agent any

    environment {
        IMAGE_NAME = "divya2057/static-web"
        TAG = "latest"
        CONTAINER_NAME = "my-static-container"
    }

    stages {

        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/divya-shreen/static_webpage-jenkins.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t divya2057/static-web:latest .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag divya2057/static-web:latest divya2057/static-web:v1.1'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                }
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push divya2057/static-web:latest'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                if [ "$(docker ps -aq -f name=$CONTAINER_NAME)" ]; then
                    docker rm -f $CONTAINER_NAME
                fi
                docker run -d -p 80:80 --name $CONTAINER_NAME $IMAGE_NAME:$TAG
                '''
            }
        }
    }
}