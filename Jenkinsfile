pipeline {
    agent any 
    
    stages{
        stage("Clone Code"){
            steps {
                echo "Cloning the code"
                git url:"https://github.com/LondheShubham153/django-notes-app.git", branch: "main"
            }
        }
        stage("Build"){
            steps {
                echo "Building the image"
                sh "docker build -t my-note-app ."
            }
        }
  stage("Pushing the image to Docker Hub") {
    steps {
        echo "Pushing image to Docker Hub"
        withCredentials([
            usernamePassword(
                credentialsId: "dockerHub",
                passwordVariable: "dockerhubpass",
                usernameVariable: "dockerhubuser" )]) {
            sh "docker login -u $dockerhubuser -p $dockerhubpass"
            sh "docker tag my-note-app $dockerhubuser/my-note-app:latest"
            sh "docker push $dockerhubuser/my-note-app:latest"
        }
    }
}

        stage("Deploy"){
            steps {
                echo "Deploying the container"
                sh "docker-compose down && docker-compose up -d"
                
            }
        }
    }
}
