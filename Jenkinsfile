pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        git 'https://github.com/<your-username>/student-app.git'
      }
    }
    stage('Build Image') {
      steps {
        sh 'docker build -t darshini3101/student-app .'
      }
    }
    stage('Push Image') {
      steps {
          sh 'docker push darshini3101/student-app'
      }
    }
  }
}

