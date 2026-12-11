
pipeline {
    agent any

    stages {

        stage('Maven Check') {
            steps {
        bat 'where mvn'
        bat 'mvn -version'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Project Checkout'
            }
        }

        stage('Java Version') {
            steps {
                bat 'java -version'
            }
        }

        stage('Maven Version') {
            steps {
                bat 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
            archiveArtifacts artifacts: 'target/*.jar'
        }
        success {
            echo 'BUILD SUCCESSFUL'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}
