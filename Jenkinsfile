pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DEPLOY_HOST = '13.235.61.184'
        DEPLOY_USER = 'ubuntu'
        APP_DIR = '/home/ubuntu/wards_drains'
        BRANCH = 'main'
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
                echo 'Checking Python application'

                sh '''
                    set -eu

                    python3 --version
                    python3 -m compileall -q app.py
                    test -f requirements.txt

                    echo "Python validation successful"
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying Flask application to EC2'

                sshagent(credentials: ['flask-ec2-ssh']) {

                    sh '''
                        set -eu

                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=accept-new \
                            "${DEPLOY_USER}@${DEPLOY_HOST}" \
                            "APP_DIR='${APP_DIR}' BRANCH='${BRANCH}' bash -s" <<'REMOTE'

                        set -eu

                        echo "Connected to Flask EC2"

                        cd "$APP_DIR"

                        echo "Pulling latest code from GitHub"

                        git fetch origin "$BRANCH"
                        git reset --hard "origin/$BRANCH"

                        echo "Setting up Python virtual environment"

                        if ! python3 -m venv .venv; then
                            sudo apt-get update
                            sudo apt-get install -y python3-venv
                            python3 -m venv .venv
                        fi

                        echo "Installing Python dependencies"

                        .venv/bin/python -m pip install --upgrade pip
                        .venv/bin/python -m pip install -r requirements.txt

                        echo "Restarting Flask application"

                        sudo /usr/bin/systemctl restart wards-drains

                        echo "Checking Flask service status"

                        sudo /usr/bin/systemctl is-active --quiet wards-drains

                        echo "Flask application deployed successfully"

                        REMOTE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Flask application deployed successfully!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output'
        }

        always {
            echo 'Jenkins pipeline execution completed'
        }
    }
}
