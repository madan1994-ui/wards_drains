pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '068648884499'
        ECR_REPO = 'flask-repo'

        DEPLOY_HOST = '13.201.74.64'
        DEPLOY_USER = 'ubuntu'

        CONTAINER_NAME = 'wards-drains'
        HOST_PORT = '80'
        CONTAINER_PORT = '8000'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    set -eu

                    test -f Dockerfile
                    test -f app.py
                    test -f requirements.txt

                    docker --version
                    aws --version

                    echo "Validation successful"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.ECR_REGISTRY =
                        "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    env.IMAGE_URI =
                        "${ECR_REGISTRY}/${ECR_REPO}"

                    env.IMAGE_TAG = "${BUILD_NUMBER}"
                }

                sh '''
                    set -eu

                    echo "Building Docker image"

                    docker build \
                        -t "$IMAGE_URI:$IMAGE_TAG" \
                        -t "$IMAGE_URI:latest" .

                    echo "Docker image built successfully"
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    set -eu

                    echo "Checking Jenkins AWS IAM Role"

                    aws sts get-caller-identity

                    echo "Logging into AWS ECR"

                    aws ecr get-login-password \
                        --region "$AWS_REGION" |
                    docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"

                    echo "Pushing Docker image"

                    docker push "$IMAGE_URI:$IMAGE_TAG"
                    docker push "$IMAGE_URI:latest"

                    echo "Image pushed successfully"
                '''
            }
        }

        stage('Deploy to Application EC2') {
            steps {
                sshagent(credentials: ['flask-ec2-ssh']) {

                    sh '''
                        set -eu

                        echo "Connecting to Application EC2"

                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=accept-new \
                            "$DEPLOY_USER@$DEPLOY_HOST" \
                            "AWS_REGION='$AWS_REGION' \
                             IMAGE_URI='$IMAGE_URI' \
                             IMAGE_TAG='$IMAGE_TAG' \
                             CONTAINER_NAME='$CONTAINER_NAME' \
                             HOST_PORT='$HOST_PORT' \
                             CONTAINER_PORT='$CONTAINER_PORT' \
                             bash -s" <<'REMOTE'

set -eu

echo "Connected to Application EC2"

echo "Logging into AWS ECR"

aws ecr get-login-password \
    --region "$AWS_REGION" |
sudo docker login \
    --username AWS \
    --password-stdin \
    "$(echo "$IMAGE_URI" | cut -d/ -f1)"

echo "Pulling latest application image"

sudo docker pull "$IMAGE_URI:$IMAGE_TAG"

echo "Removing old container if present"

sudo docker rm -f "$CONTAINER_NAME" || true

echo "Starting new Docker container"

sudo docker run -d \
    --name "$CONTAINER_NAME" \
    --restart unless-stopped \
    -p "$HOST_PORT:$CONTAINER_PORT" \
    "$IMAGE_URI:$IMAGE_TAG"

echo "Checking container status"

sudo docker ps --filter "name=$CONTAINER_NAME"

echo "Docker deployment completed successfully"

REMOTE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker application deployed!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output'
        }

        always {
            echo 'Jenkins pipeline execution completed'
        }
    }
}
