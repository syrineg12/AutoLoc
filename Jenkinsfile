
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Recuperation du projet depuis GitHub'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Execution des tests unitaires'
                sh 'chmod +x mvnw'
                sh './mvnw -B clean test'
            }
        }

        stage('Package') {
            steps {
                echo 'Creation du livrable'
                sh './mvnw -B package -DskipTests'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executee avec succes !'
        }
        failure {
            echo 'La pipeline a echoue !'
        }
    }
}
