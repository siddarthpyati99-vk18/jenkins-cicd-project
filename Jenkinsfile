pipeline {
  agent any

  stages {
    stage('Build'){
      steps{
        echo 'Starting application builds...'
        sh 'ls -la'
        echo 'Build completed!'
      }
    }
    
    stage('Test') {
      steps { 
        echo 'Testing application...'
        sh 'test -f index.html'
        echo 'Test passed! index.html exists.'
      }
    }
  }
}
