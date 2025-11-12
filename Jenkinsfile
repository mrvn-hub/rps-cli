pipeline {
    agent { docker { image 'python:3.14.0-alpine3.22' } }
    stages {
        stage('build') {
            steps {
                bat 'python --version'
                bat 'echo "Building the project..."'
            }
        }
    }
}