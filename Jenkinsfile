pipeline {
    agent {
        docker 'postman/newman:latest'
    }

    stages {
        stage('lancer le test') {
            steps {
                sh 'newman run collection.json'
            }
        }
    }
}
