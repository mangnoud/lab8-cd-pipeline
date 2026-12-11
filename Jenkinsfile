pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    environment {
        DOCKER_USER     = 'duongnam185'
        DOCKER_IMAGE    = "${DOCKER_USER}/devops-lab8-app"
        DOCKER_TAG      = "${env.BUILD_NUMBER}"
        CONTAINER_NAME  = 'lab8-cd-production'
        APP_PORT        = '3002'
    }

    stages {
        stage('Checkout') {
            steps {
                echo ' CD STEP 1/6: CHECKOUT'
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                echo ' CD STEP 2/6: BUILD IMAGE'
                sh '''
                    docker build \
                        -t ${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -t ${DOCKER_IMAGE}:latest \
                        .
                '''
            }
        }

        stage('Docker Scan') {
            steps {
                echo ' CD STEP 3/6: SCAN IMAGE'
                sh '''
                    docker scout quickview ${DOCKER_IMAGE}:${DOCKER_TAG} || echo "  Scout not available — skip"
                '''
            }
        }

        stage('Push to Registry') {
            steps {
                echo ' CD STEP 4/6: PUSH TO DOCKER HUB'
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials_1', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_PASS')]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                        printf '%s' "$HUB_PASS" | docker login -u "$HUB_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                echo ' CD STEP 5/6: DEPLOY CONTAINER'
                sh '''
                    # Stop & remove container cũ nếu có
                    docker stop ${CONTAINER_NAME} 2>/dev/null || true
                    docker rm ${CONTAINER_NAME} 2>/dev/null || true

                    # Deploy container mới
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p 127.0.0.1:${APP_PORT}:3000 \
                        -e NODE_ENV=production \
                        --restart unless-stopped \
                        ${DOCKER_IMAGE}:${DOCKER_TAG}
                '''
            }
        }

        stage('Verify Deploy') {
            steps {
                echo ' CD STEP 6/6: VERIFY'
                sh '''
                    curl --retry 15 --retry-delay 2 --retry-connrefused -fsS http://host.docker.internal:${APP_PORT}/health
                    echo ""
                    curl -fsS http://host.docker.internal:${APP_PORT}/
                '''
            }
        }
    }

    post {
        success {
            echo " CD PIPELINE SUCCESS — Deployed ${DOCKER_IMAGE}:${DOCKER_TAG}"
        }
        failure {
            echo " CD PIPELINE FAILED — Check logs!"
        }
        always {
            cleanWs()
        }
    }
}
