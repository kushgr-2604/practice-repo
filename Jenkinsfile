pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Student Portal'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Student Portal'
                sh 'test -f index.html'
            }
        }
    }
}
