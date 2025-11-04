// Yeh file banao "Jenkinsfile" naam se (koi extension nahi)
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'mkdir -p build && cp index.html build/'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'node test.js'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying...'
            }
        }
    }
}
