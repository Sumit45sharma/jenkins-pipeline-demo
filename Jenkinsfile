pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "myapp-image"
        DOCKER_CONTAINER = "myapp-container"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Sumit45sharma/jenkins-pipeline-demo.git'
            }
        }

        stage('Build') {
            steps {
                script {
                    echo "Building Docker image..."
                    sh 'docker build -t ${DOCKER_IMAGE} .'
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    echo "Running tests..."
                    sh 'npm test'
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    echo "Deploying container..."
                    sh 'docker rm -f ${DOCKER_CONTAINER} || true'
                    sh 'docker run -d --name ${DOCKER_CONTAINER} -p 3000:3000 ${DOCKER_IMAGE}'
                }
            }
        }
    }

    post {
        always {
            echo "Cleaning up workspace..."
            cleanWs()
        }
    }
}
