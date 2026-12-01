pipeline {
  agent any
  
  environment{
    IMAGE_NAME='my-web-app'
    IMAGE_TAG="build-${BUILD_NUMBER}"
  }
    

  stages {
    stage('Checkout'){
      steps{
        echo 'Checking the source code..'
        checkout scm
      }
    }
    
    stage('Build Docker Image'){
      steps{
        echo 'Building Docker Image'
        sh  'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
      }
    }
    
    stage('Test Docker Image') {
      steps { 
        echo 'Testing Docker Image...'
        sh 'docker image inspect ${IMAGE_NAME}:${IMAGE_TAG} > /dev/null'
        echo 'Docker Image build Successfully!'
      }
    }
    stage('Deploying Container'){
      steps {
        echo 'Deploying application container...'

        sh 'docker rm -f jenkins-cicd-web 2>/dev/null || true'

        sh  'docker run -d --restart unless-stopped --name jenkins-cicd-web  -p 8084:80 ${IMAGE_NAME}:${IMAGE_TAG}'
        echo 'Application container Deployed'
  }
 }
}
  post {
    success {
      echo 'Docker CI Pipeline completed successfully'
    }
    failure {
      echo 'Docker CI pipeline failed'
    }
  }
}
