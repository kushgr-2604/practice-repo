pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/kushgr-2604/pratice-repo.git'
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
