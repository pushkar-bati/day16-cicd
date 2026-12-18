
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'pushkarbati/day16-cicd'
        IMAGE_TAG = "${BUILD_NUMBER}"
        K8S_NAMESPACE = 'default'
        K8S_DEPLOYMENT = 'ci-demo'
        K8S_CONTAINER = 'app'
        SOURCE_KUBECONFIG = '/var/lib/jenkins/.kube/config'
        KUBECONFIG = "${WORKSPACE}/.kube/config"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                      -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Configure Kubernetes') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'k8s-deployer-token',
                        variable: 'K8S_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        mkdir -p "$(dirname "$KUBECONFIG")"

                        K8S_SERVER=$(kubectl \
                          --kubeconfig="$SOURCE_KUBECONFIG" \
                          config view --minify \
                          -o jsonpath='{.clusters[0].cluster.server}')

                        K8S_CA_PATH=$(kubectl \
                          --kubeconfig="$SOURCE_KUBECONFIG" \
                          config view --minify \
                          -o jsonpath='{.clusters[0].cluster.certificate-authority}')

                        cp "$K8S_CA_PATH" \
                          "$WORKSPACE/.kube/ca.crt"

                        kubectl config set-cluster minikube \
                          --server="$K8S_SERVER" \
                          --certificate-authority="$WORKSPACE/.kube/ca.crt" \
                          --embed-certs=true

                        kubectl config set-credentials jenkins-deployer \
                          --token="$K8S_TOKEN"

                        kubectl config set-context jenkins-context \
                          --cluster=minikube \
                          --user=jenkins-deployer \
                          --namespace="$K8S_NAMESPACE"

                        kubectl config use-context jenkins-context
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl set image \
                      deployment/${K8S_DEPLOYMENT} \
                      ${K8S_CONTAINER}=${DOCKER_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    kubectl rollout status \
                      deployment/${K8S_DEPLOYMENT} \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments -n ${K8S_NAMESPACE}
                    kubectl get pods -n ${K8S_NAMESPACE}
                    
                '''
            }
        }
    }

    post {
        always {
            sh '''
                rm -rf "$WORKSPACE/.kube"
            '''
        }
    }
}
