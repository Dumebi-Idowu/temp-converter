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
                echo 'Installing Python and pytest...'
                sh '''
                    apt-get update -y
                    apt-get install -y python3 python3-pip
                    pip3 install pytest --break-system-packages
                '''
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'python3 -m pytest test_converter.py -v'
            }
        }
    }

    post {
        success { echo 'All tests passed! ✅' }
        failure { echo 'Tests failed. Check the logs.' }
    }
}