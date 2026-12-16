
pipeline {
    agent any

    environment {
        JAVA_HOME = '/usr/lib/jvm/java-21-openjdk-amd64'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
        DOCKER_IMAGE = 'pradeepydv90/devops-java-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-private-repo',
                    url: 'https://github.com/pradeepcloudlab/Devops-java-demo.git'
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    java -version
                    mvn -version
                    docker --version
                '''
            }
        }

        stage('Maven Build and Test') {
            steps {
                sh 'mvn -B clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" \
                        -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"
                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'deployment-server-ip',
                        variable: 'DEPLOY_HOST'
                    )
                ]) {
                    sshagent(credentials: ['deployment-ssh-key']) {
                        sh '''
                            ssh -o StrictHostKeyChecking=accept-new \
                                ubuntu@"$DEPLOY_HOST" "
                                    set -e

                                    if ! command -v docker >/dev/null 2>&1; then
                                        sudo apt-get update
                                        sudo apt-get install -y docker.io
                                    fi

                                    sudo apt-get update
                                    sudo apt-get install -y curl

                                    sudo systemctl enable --now docker

                                    echo 'Pulling latest application image...'
                                    sudo docker pull $DOCKER_IMAGE:$BUILD_NUMBER

                                    echo 'Removing old container...'
                                    sudo docker rm -f java-demo || true

                                    echo 'Starting new Spring Boot container...'
                                    sudo docker run -d \
                                        --name java-demo \
                                        --restart unless-stopped \
                                        -p 8080:8080 \
                                        $DOCKER_IMAGE:$BUILD_NUMBER

                                    echo 'Waiting for application startup...'
                                    sleep 10

                                    echo 'Checking application health...'
                                    curl --fail --silent \
                                        http://localhost:8080/health

                                    echo ''
                                    echo 'Container status:'
                                    sudo docker ps

                                    echo 'Application logs:'
                                    sudo docker logs --tail 30 java-demo
                                "
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo 'SUCCESS: Application built, tested, pushed and deployed to AWS EC2!'
        }
        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }
    }
}
