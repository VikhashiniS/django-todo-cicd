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
                sh 'git log -1 --oneline && ls -la'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 --version && test -f manage.py && echo "Django repo ready"'
            }
        }
        stage('Deploy') {
            steps {
                sh 'echo "Pipeline loaded from Jenkinsfile in GitHub"'
            }
        }
    }
}
