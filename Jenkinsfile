pipeline {
    agent any
    stages {
        stage('Compile') {
            steps {
                sh 'javac HyderabadCleaningServiceServer.java'
            }
        }
        stage('Run Server') {
            steps {
                sh 'java HyderabadCleaningServiceServer'
            }
        }
    }
}
