pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/amoolya1/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\kruth\\AppData\\Local\\Python\\pythoncore-3.14-64\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\kruth\\AppData\\Local\\Python\\pythoncore-3.14-64\\python.exe" -m pytest test_result.py -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed!'
        }
    }
}
