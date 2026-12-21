pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Images') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
          sh 'docker build -t $DOCKERHUB_USER/taskmanager-backend:latest -t $DOCKERHUB_USER/taskmanager-backend:$BUILD_NUMBER ./backend'
          sh 'docker build -t $DOCKERHUB_USER/taskmanager-frontend:latest -t $DOCKERHUB_USER/taskmanager-frontend:$BUILD_NUMBER ./frontend'
        }
      }
    }
    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
          sh 'echo $DOCKERHUB_PASS | docker login -u $DOCKERHUB_USER --password-stdin'
          sh 'docker push $DOCKERHUB_USER/taskmanager-backend:latest'
          sh 'docker push $DOCKERHUB_USER/taskmanager-backend:$BUILD_NUMBER'
          sh 'docker push $DOCKERHUB_USER/taskmanager-frontend:latest'
          sh 'docker push $DOCKERHUB_USER/taskmanager-frontend:$BUILD_NUMBER'
        }
      }
    }
    stage('Deploy') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
          sh 'docker compose -p task-manager-pipeline -f docker-compose.deploy.yml up -d'
        }
        sh 'docker ps'
      }
    }
  }
}
