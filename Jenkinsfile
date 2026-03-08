pipeline {
    agent any

    environment {
        DOCKER_HUB_USER = 'quangdm006'
        BACKEND_IMAGE = "${DOCKER_HUB_USER}/backend"
        FRONTEND_IMAGE = "${DOCKER_HUB_USER}/frontend"
        KUBECONFIG = '/var/jenkins_home/.kube/config'
        PROJECT_DIR = '/home/quangdm/final-lab'
    }

    stages {
        stage('Build Images') {
            steps {
                sh "docker build -t ${BACKEND_IMAGE}:${BUILD_NUMBER} ${PROJECT_DIR}/backend"
                sh "docker build -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} ${PROJECT_DIR}/frontend"
            }
        }

        stage('Push Images') {
            steps {
                sh "docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}"
                sh "docker push ${FRONTEND_IMAGE}:${BUILD_NUMBER}"
                sh "docker tag ${BACKEND_IMAGE}:${BUILD_NUMBER} ${BACKEND_IMAGE}:latest"
                sh "docker tag ${FRONTEND_IMAGE}:${BUILD_NUMBER} ${FRONTEND_IMAGE}:latest"
                sh "docker push ${BACKEND_IMAGE}:latest"
                sh "docker push ${FRONTEND_IMAGE}:latest"
            }
        }

        stage('Deploy to Minikube') {
            steps {
                sh "kubectl --kubeconfig=${KUBECONFIG} apply -f ${PROJECT_DIR}/k8s/"
                sh "kubectl --kubeconfig=${KUBECONFIG} rollout restart deployment/backend"
                sh "kubectl --kubeconfig=${KUBECONFIG} rollout restart deployment/frontend"
            }
        }

        stage('Verify') {
            steps {
                sh "kubectl --kubeconfig=${KUBECONFIG} get pods"
            }
        }
    }

    post {
        success {
            echo 'Deploy thÃ nh cÃ´ng! í ¼í¾‰'
        }
        failure {
            echo 'Deploy tháº¥t báº¡i! Kiá»ƒm tra logs.'
        }
    }
}
