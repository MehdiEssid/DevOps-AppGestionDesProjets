pipeline {
    agent any
    environment {
        DOCKERHUB_USER = 'essidd'
        COMPOSE_PROJECT_NAME = 'devops-appgestiondesprojets'
    }
    stages {
        stage('Build des images') {
            steps {
                retry(3) {
                    sh 'docker compose build'
                }
            }
        }
        stage('Push sur Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    retry(3) {
                        sh 'docker compose push backend frontend'
                    }
                }
            }
        }
        stage('Deploiement') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }
    post {
        always {
            sh 'docker logout'
        }
    }
}
