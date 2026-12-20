pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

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
                sh 'ls -l target/*.jar'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline executee avec succes !'
        }
        failure {
            echo 'La pipeline a echoue !'
            mail to: 'guizanisyrine@gmail.com',
                 subject: "Echec du build ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: """Le build ${env.JOB_NAME} #${env.BUILD_NUMBER} a echoue.

Voir les details : ${env.BUILD_URL}console"""
        }
    }
}