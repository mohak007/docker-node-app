pipeline {
    agent { label 'ubuntu-Agent' }

    environment {
        APP_IMAGE = "docker-node-app"
        DOCKERHUB_IMAGE = "mohakkataria007/docker-node-app"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                url: 'https://github.com/mohak007/docker-node-app.git',
		credentialsId: 'github-cred'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $APP_IMAGE:latest .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    
                    docker tag $APP_IMAGE:latest $DOCKERHUB_IMAGE:latest
                    
                    docker push $DOCKERHUB_IMAGE:latest
                    
                    docker logout
                    '''
                }
            }
        }
    }
}
