pipeline {

    agent {
        kubernetes {
            defaultContainer 'node-tool'
            yamlFile 'agent-node.yaml'
        }
    }
    stages {
        stage("CI - Activacion de pnpm"){
            steps{
                sh 'corepack enable'
                sh 'node --version'
                sh 'pnpm --version'
            }
        }
        stage("CI - Instalacion de dependencias"){
            steps{
                sh 'pnpm install --frozen-lockfile'
            }
        }
        stage("CI - Ejecucion de linter"){
            steps{
                sh 'pnpm lint'
            }
        }
        stage("CI - Ejecucion de testing"){
            steps{
                sh 'pnpm test'
            }
        }
        stage("CI - Construccion de aplicacion"){
            steps{
                sh 'pnpm build'
            }
        }
        stage("CD - Construccion de imagen y delivery"){
            steps{
                container("buildkit"){
                    sh 'buildctl-daemonless.sh -v'
                    sh '''
                    
                    export DOCKER_CONFIG=/docker-config/dockerhub

                    buildctl-daemonless.sh build \
                    --frontend dockerfile.v0 \
                    --local context=. \
                    --local dockerfile=. \
                    --output type=image,"name=carlosmarind/curso-contenedores:latest",push=true
                    '''
                }
            }

        }
    }
}