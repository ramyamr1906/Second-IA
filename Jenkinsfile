pipeline {

    agent any
    
    

    environment {
        DOCKER_IMAGE = 'ramyamr1906/second-ia'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Java application'
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Performing SonarQube analysis'

                withSonarQubeEnv('SonarQube') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar -Dsonar.projectKey=Second-IA -Dsonar.scanner.skipJreProvisioning=true'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'

                bat 'docker build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Docker Hub Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {

                    bat 'echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER% --password-stdin'

                    bat 'docker push %DOCKER_IMAGE%:latest'

                    bat 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Second-IA pipeline completed successfully!'
        }

        failure {
            echo 'Second-IA pipeline failed. Check the console output.'
        }
    }
}