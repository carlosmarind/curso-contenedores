pipeline {

    agent {
        kubernetes {
            defaultContainer 'node-tool'
            yamlFile 'agent-node.yaml'
        }
    }

    environment{
        // Repositorio de destino en Docker Hub, sin etiqueta.
        DH_REPO = 'carlosmarind/curso-contenedores'
        // Namespace de la aplicacion que se actualizara durante el despliegue.
        K8S_NAMESPACE = 'curso-contenedores'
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
                    
                    IMAGE_TAG="${GIT_COMMIT:0:7}"
                    export DOCKER_CONFIG=/docker-config/dockerhub

                    buildctl-daemonless.sh build \
                    --frontend dockerfile.v0 \
                    --local context=. \
                    --local dockerfile=. \
                    --output type=image,"name=${DH_REPO}:${IMAGE_TAG}",push=true
                    '''
                }
            }

        }
        stage('CD - Despliegue continuo'){
            steps{
                container('kubectl-tool'){
                    withKubeConfig([credentialsId: 'kubernetes-config']){
                        sh '''
                            IMAGE_TAG="${GIT_COMMIT:0:7}"

                            kubectl -n ${K8S_NAMESPACE} set image deployment/curso-contenedores curso-contenedores=${DH_REPO}:${IMAGE_TAG}

                            kubectl -n ${K8S_NAMESPACE} rollout status deployment/curso-contenedores

                        '''
                    }
                }
            }
        }
    }
}