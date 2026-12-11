pipeline {
    agent any

    stages {
        stage('Code') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t todo-app .'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker run -d -p 8000:8000 todo-app'
            }
        }
    }
}
