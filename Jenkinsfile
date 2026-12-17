pipeline {

    agent any

    tools {
        maven 'Maven'
    }

    environment {
        DOCKER_IMAGE = 'ramyamr1906/second-ia'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Java project and running tests'

                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {

                echo 'Analysing code using SonarQube'

                withSonarQubeEnv('SonarQube') {

                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar -Dsonar.projectKey=Second-IA -Dsonar.scanner.skipJreProvisioning=true'
                }
            }
        }

        stage('Docker Build') {
            steps {

                echo 'Building Docker Image'

                bat 'docker build -t %DOCKER_IMAGE%:latest .'

            }
        }

        stage('Docker Hub Push') {
            steps {

                echo 'Pushing image to Docker Hub'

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

}
