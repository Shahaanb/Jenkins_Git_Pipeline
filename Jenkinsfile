pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'Build.bat'
            }
        }
        stage('Test') {
            steps {
                bat 'Test.bat'
            }
        }
        stage('Quality Check') {
            steps {
                bat 'Quality.bat'
            }
        }
        stage('Deploy') {
            steps {
                bat 'Deploy.bat'
            }
        }
    }
}
