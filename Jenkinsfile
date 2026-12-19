pipeline {
    agent {
        label 'docker-agent'
    }
    stages {
        stage('Cloning Repo'){
            steps {
                sh "echo git cloning"
            }
        }
        stage('compilation'){
            steps {
                sh "echo compiling the code"
            }
        }
        stage('git leaks'){
            steps {
                sh "echo git leaks detect"
            }
        }
        stage('trivy scan'){
            steps {
                sh "echo dependency files scaned using trivy"
            }
        }
        
    }
    post {
        success {
            sh "echo application is deployed"
        }
        failure {
            sh "echo application is failed"
        }
    }
}
