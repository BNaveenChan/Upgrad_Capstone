pipeline {
    agent any

    environment {
        AWS_HOST = "ubuntu@ec2-54-80-73-46.compute-1.amazonaws.com"
        AZURE_HOST = "azureuser@20.185.153.201"
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/BNaveenChan/Upgrad_Capstone.git', branch: 'main'
            }
        }
    }
    stages {
        stage('Deploy to AWS and Azure') {
            steps {
                script {
                    // Deploy to AWS
                    sshagent(['aws_key']) {
                        sh """
                            scp -o StrictHostKeyChecking=no index-aws.html $AWS_HOST:/tmp/index-aws.html && \
                            ssh -o StrictHostKeyChecking=no $AWS_HOST 'sudo mv /tmp/index-aws.html /var/www/html/index.html && sudo systemctl restart nginx'
                        """
                    }

                    // Deploy to Azure
                    sshagent(['azure_key']) {
                        sh """
                            scp -o StrictHostKeyChecking=no index-azure.html $AZURE_HOST:/tmp/index-azure.html && \
                            ssh -o StrictHostKeyChecking=no $AZURE_HOST 'sudo mv /tmp/index-azure.html /var/www/html/index.html && sudo systemctl restart nginx'
                        """
                    }
                }
            }
        }
    }
    post {
        success { echo 'Deployment completed successfully' }
        failure { echo 'Deployment failed' }
    }
}
