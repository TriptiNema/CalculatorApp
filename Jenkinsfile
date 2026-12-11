
pipeline {
    agent any

    stages {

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
                bat '"C:\\Maven\\apache-maven-3.9.16-bin\\apache-maven-3.9.16\\bin\\mvn.cmd" -version'
            }
        }

        stage('Build') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16-bin\\apache-maven-3.9.16\\bin\\mvn.cmd" clean compile'
            }
        }

        stage('Test') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16-bin\\apache-maven-3.9.16\\bin\\mvn.cmd" test'
            }
        }

        stage('Package') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16-bin\\apache-maven-3.9.16\\bin\\mvn.cmd" package'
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
