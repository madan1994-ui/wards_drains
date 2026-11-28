pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DEPLOY_HOST = 'FLASK_EC2_13.235.61.184'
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
                echo 'Checking Python syntax'

                sh '''
                    python3 --version
                    python3 -m compileall -q app.py
                    test -f requirements.txt
                    echo "Validation successful"
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying Flask application'

                sshagent(credentials: ['flask-ec2-ssh']) {
                    sh '''
                        ssh -o BatchMode=yes \
                        ubuntu@$FLAK_EC2_13.235.61.184 \
                        "set -e &&
                         cd $APP_DIR &&
                         git fetch origin $BRANCH &&
                         git reset --hard origin/$BRANCH &&
                         uv pip install --python .venv/bin/python -r requirements.txt &&
                         sudo /usr/bin/systemctl restart wards-drains &&
                         sudo /usr/bin/systemctl is-active --quiet wards-drains"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Flask application deployed!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output'
        }
    }
}
