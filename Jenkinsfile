pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Executing Stage: Checkout - Fetching code from SCM...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Executing Stage: Build - Compiling application...'
            }
        }
        stage('Test') {
            steps {
                echo 'Executing Stage: Test - Running unit tests...'
            }
        }
    }
}