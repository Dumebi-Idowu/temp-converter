pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }
        stage('Setup') {
            steps {
                echo 'Checking Python version...'
                bat 'python --version'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'python -m pytest test_converter.py -v'
            }
        }
    }

    post {
        success { echo 'All tests passed!' }
        failure { echo 'Tests failed. Check the logs.' }
    }
}