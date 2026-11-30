
pipeline {
    agent {
        label 'python'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies'

                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    python -m pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running automated tests'

                sh '''
                    . venv/bin/activate
                    python -m pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Task Manager Docker image'

                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }

                sh '''
                    docker build --pull \
                        -t task-manager:latest \
                        -t task-manager:${GIT_COMMIT_SHORT} \
                        .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Verifying Docker image'

                sh '''
                    docker image inspect task-manager:latest

                    docker image inspect \
                        task-manager:${GIT_COMMIT_SHORT}

                    echo "Docker image successfully created!"
                    echo "Commit: ${GIT_COMMIT_SHORT}"
                '''
            }
        }

        stage('Publish Docker Image to GHCR') {
            steps {
                echo 'Publishing Docker images to GitHub Container Registry'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-credentials',
                        usernameVariable: 'GHCR_USERNAME',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        trap 'docker logout ghcr.io >/dev/null 2>&1 || true' EXIT

                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            --username "$GHCR_USERNAME" \
                            --password-stdin

                        docker tag task-manager:latest \
                            ghcr.io/rgodia/task-manager:latest

                        docker tag task-manager:${GIT_COMMIT_SHORT} \
                            ghcr.io/rgodia/task-manager:${GIT_COMMIT_SHORT}

                        docker push ghcr.io/rgodia/task-manager:latest

                        docker push \
                            ghcr.io/rgodia/task-manager:${GIT_COMMIT_SHORT}
                    '''
                }
            }
        }

        stage('Test Kubernetes Authentication') {
            steps {
                echo 'Testing authenticated access to Kubernetes'

                withCredentials([
                    string(
                        credentialsId: 'kubernetes-deployer-token',
                        variable: 'K8S_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        printf 'header = "Authorization: Bearer %s"\\n' \
                            "$K8S_TOKEN" | \
                        curl \
                            --fail \
                            --silent \
                            --show-error \
                            --cacert /etc/kubernetes/minikube-ca.crt \
                            --config - \
                            --output /dev/null \
                            --write-out 'Kubernetes API response: HTTP %{http_code}\\n' \
                            https://192.168.49.2:8443/apis/apps/v1/namespaces/default/deployments/task-manager

                        echo "Kubernetes authentication and authorization successful!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI, Docker build, GHCR publishing and Kubernetes authentication completed!'
        }

        failure {
            echo 'FAILED: Check the console output for errors.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
