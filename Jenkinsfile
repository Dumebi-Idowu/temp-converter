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
                sh 'python3 --version'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'pip install pytest --break-system-packages && python3 -m pytest test_converter.py -v'
            }
        }
    }

    post {
        success { echo 'All tests passed! ✅' }
        failure { echo 'Tests failed. Check the logs.' }
    }
}