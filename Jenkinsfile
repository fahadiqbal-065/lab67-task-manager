pipeline {
  agent any
  environment {
    DOCKERHUB_USER = '921231'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Images') {
      steps {
        sh 'docker build -t $DOCKERHUB_USER/taskmanager-backend:latest -t $DOCKERHUB_USER/taskmanager-backend:$BUILD_NUMBER ./backend'
        sh 'docker build -t $DOCKERHUB_USER/taskmanager-frontend:latest -t $DOCKERHUB_USER/taskmanager-frontend:$BUILD_NUMBER ./frontend'
      }
    }
    stage('Push to Docker Hub') {
      steps {
        sh 'docker push $DOCKERHUB_USER/taskmanager-backend:latest'
        sh 'docker push $DOCKERHUB_USER/taskmanager-backend:$BUILD_NUMBER'
        sh 'docker push $DOCKERHUB_USER/taskmanager-frontend:latest'
        sh 'docker push $DOCKERHUB_USER/taskmanager-frontend:$BUILD_NUMBER'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker compose -p task-manager-pipeline -f docker-compose.deploy.yml up -d'
        sh 'docker ps'
      }
    }
  }
}
