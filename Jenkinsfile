pipeline {
    agent any
    stages {
        stage('Pull') {
            steps {
                git 'https://github.com/<yourname>/flask-backend.git'
            }
        }
        stage('Install') {
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }
        stage('Restart') {
            steps {
                sh 'pm2 restart flask || pm2 start app.py --name flask'
            }
        }
    }
}
