pipeline {

    agent {
        kubernetes {
            defaultContainer 'herramientas'
            yamlFile 'agent-node.yaml'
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