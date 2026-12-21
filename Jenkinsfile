
pipeline {
    agent any

    environment {
        DOCKER = "C:/Users/STUDENT/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
        IMAGE_NAME = "my-website"
        CONTAINER_NAME = "my-website-container"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub...'
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                bat '"%DOCKER%" --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat '"%DOCKER%" build -t %IMAGE_NAME% .'
            }
        }

        stage('Stop Existing Container') {
            steps {
                bat '''
                "%DOCKER%" stop %CONTAINER_NAME% || exit /b 0
                "%DOCKER%" rm %CONTAINER_NAME% || exit /b 0
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Starting Docker container...'
                bat '"%DOCKER%" run -d --name %CONTAINER_NAME% -p 8081:80 %IMAGE_NAME%'
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: Docker image built and container started!'
            echo 'Open http://localhost:8081 to view your website.'
        }

        failure {
            echo 'BUILD FAILED: Please check the Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
