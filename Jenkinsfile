pipeline {
    agent any

    environment {
        AWS_REGION   = 'ap-south-1'
        CLUSTER_NAME = 'reviewapp-cluster'
    }

    stages {
        stage('Checkout Manifests') {
            steps {
                checkout scm
            }
        }

        stage('Connect to EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig --region $AWS_REGION --name $CLUSTER_NAME
                    kubectl get nodes
                '''
            }
        }

        stage('Deploy Storage & MySQL') {
            steps {
                sh '''
                    kubectl apply -f gp3-sc.yaml
                    kubectl apply -f mysql.yaml
                    kubectl rollout status deployment/mysql-deployment --timeout=180s
                '''
            }
        }

        stage('Deploy ReviewApp to EKS') {
            steps {
                sh '''
                    kubectl apply -f reviewapp.yaml
                    kubectl rollout restart deployment/reviewapp-deployment
                    kubectl rollout status deployment/reviewapp-deployment --timeout=180s
                '''
            }
        }

        stage('Get Public LoadBalancer URL') {
            steps {
                sh '''
                    echo "Waiting for AWS LoadBalancer DNS..."
                    sleep 15
                    kubectl get svc reviewapp-lb
                '''
            }
        }
    }
}
