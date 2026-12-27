pipeline {
    agent {
        label 'jenkins-agent'
    }

    environment {
        APP_NAME = "chat-app-pipeline"
        RELEASE = "1.0.0"
        DOCKER_USER = "om0126"
        DOCKER_PASS = 'docker-hub'
        IMAGE_NAME = "${DOCKER_USER}/${APP_NAME}"
        IMAGE_TAG = "${RELEASE}-${BUILD_NUMBER}"
        JENKINS_API_TOKEN = credentials('JENKINS_API_TOKEN')
    }

    stages {
        stage('Cleanup Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from SCM') {
            steps {
                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/OM0126/chatapp_with_jenkins'
            }
        }

        stage('Build Application') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    set +x
                    set -e

                    . venv/bin/activate

                    export DB_NAME=chatapp_test
                    export DB_USER=postgres
                    export DB_PASSWORD=$(python -c "import secrets; print(secrets.token_hex(16))")
                    export DB_HOST=127.0.0.1

                    DB_CONTAINER=$(docker run -d \
                        -e POSTGRES_DB="$DB_NAME" \
                        -e POSTGRES_USER="$DB_USER" \
                        -e POSTGRES_PASSWORD="$DB_PASSWORD" \
                        -p 127.0.0.1::5432 \
                        postgres:16)

                    trap 'docker rm -fv "$DB_CONTAINER"' EXIT

                    export DB_PORT=$(docker port "$DB_CONTAINER" 5432/tcp | cut -d: -f2)

                    for i in $(seq 1 30); do
                        docker exec "$DB_CONTAINER" pg_isready -h 127.0.0.1 -U postgres -d "$DB_NAME" && break
                        sleep 2
                    done

                    python manage.py migrate --noinput
                    python manage.py test
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'

                    withSonarQubeEnv(credentialsId: 'sonarqube') {
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=ChatApp -Dsonar.exclusions=venv/**"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    waitForQualityGate abortPipeline: false,
                        credentialsId: 'sonarqube'
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('', DOCKER_PASS) {
                        def docker_image = docker.build("${IMAGE_NAME}")

                        docker_image.push("${IMAGE_TAG}")
                        docker_image.push('latest')
                    }
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                script {
                    sh '''
                        docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy image \
                        "${IMAGE_NAME}:${IMAGE_TAG}" \
                        --no-progress \
                        --scanners vuln \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --format table
                    '''
                }
            }
        }

        stage('Cleanup Artifacts') {
            steps {
                script {
                    sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker rmi ${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Trigger CD Pipeline') {
            steps {
                script {
                    sh '''
                        set +x
                        curl --fail --silent --show-error \
                        --user "devops:${JENKINS_API_TOKEN}" \
                        -X POST \
                        -H "cache-control: no-cache" \
                        -H "content-type: application/x-www-form-urlencoded" \
                        --data "IMAGE_TAG=${IMAGE_TAG}" \
                        "http://ec2-54-237-229-62.compute-1.amazonaws.com:8080/job/chat-app-cd/buildWithParameters?token=gitops-token"
                    '''
                }
            }
        }
    }
}