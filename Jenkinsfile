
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

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying the commit-specific image to Kubernetes'

                withCredentials([
                    string(
                        credentialsId: 'kubernetes-deployer-token',
                        variable: 'K8S_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        umask 077

                        KUBECONFIG_FILE="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG_FILE"' EXIT

                        # Create a temporary kubeconfig without exposing the token
                        python3 - "$KUBECONFIG_FILE" <<'PY'
import json
import os
import sys

config_path = sys.argv[1]

config = {
    "apiVersion": "v1",
    "kind": "Config",
    "clusters": [
        {
            "name": "minikube",
            "cluster": {
                "server": "https://192.168.49.2:8443",
                "certificate-authority": "/etc/kubernetes/minikube-ca.crt"
            }
        }
    ],
    "users": [
        {
            "name": "jenkins-deployer",
            "user": {
                "token": os.environ["K8S_TOKEN"]
            }
        }
    ],
    "contexts": [
        {
            "name": "jenkins-deployer@minikube",
            "context": {
                "cluster": "minikube",
                "user": "jenkins-deployer",
                "namespace": "default"
            }
        }
    ],
    "current-context": "jenkins-deployer@minikube"
}

with open(config_path, "w") as config_file:
    json.dump(config, config_file)

os.chmod(config_path, 0o600)
PY

                        # The kubeconfig now contains the credential
                        unset K8S_TOKEN

                        echo "Deploying image tag: ${GIT_COMMIT_SHORT}"

                        kubectl \
                            --kubeconfig="$KUBECONFIG_FILE" \
                            --namespace default \
                            set image deployment/task-manager \
                            task-manager=ghcr.io/rgodia/task-manager:${GIT_COMMIT_SHORT}

                        echo "Waiting for Kubernetes rollout..."

                        kubectl \
                            --kubeconfig="$KUBECONFIG_FILE" \
                            --namespace default \
                            rollout status deployment/task-manager \
                            --timeout=180s

                        echo "Checking application health..."

                        curl \
                            --fail \
                            --silent \
                            --show-error \
                            --retry 5 \
                            --retry-connrefused \
                            --retry-delay 2 \
                            --max-time 10 \
                            --write-out '\\nApplication health check: HTTP %{http_code}\\n' \
                            http://192.168.49.2:30080/health

                        echo "Kubernetes deployment and health check successful!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI, GHCR publishing, Kubernetes deployment and health verification completed!'
        }

        failure {
            echo 'FAILED: Check the console output for errors.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
