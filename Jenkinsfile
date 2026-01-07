pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        git 'https://github.com/Sai-Darshini/student-app.git'
      }
    }
    stage('Build Image') {
      steps {
        sh 'docker build -t darshini3101/student-app .'
      }
    }
    stage('Push Image') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            sh '''
              echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
              docker push darshini3101/student-app
            '''
        }
    }
}
  }
}

