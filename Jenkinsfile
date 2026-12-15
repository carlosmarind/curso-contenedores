pipeline {

    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
    containers:
      - name: herramientas
        image: alpine:3.23
        command:
          - cat
        tty: true
      - name: node-tools
        image: node:24
        command:
          - cat
        tty: true
'''
        }
    }
    stages {
        stage("primer paso"){
            steps{
                sh 'echo "saludos desde el terminal en mi primer stage de jenkins"'
                sh 'echo "saludos otra vez desde el terminal en mi primer stage de jenkins"'
            }
        }
        stage("segundo paso"){
            steps{
                sh 'echo "saludos desde el terminal en mi segundo stage de jenkins"'
                sh 'echo "saludos otra vez desde el terminal en mi segundo stage de jenkins"'
            }
        }
        stage("tercer paso"){
            steps{
                    container("node-tool"){
                        sh "node -v"
                    }
            }
        }
    }
}