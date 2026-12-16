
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
                                    if ! command -v docker >/dev/null 2>&1; then
                                        sudo apt-get update
                                        sudo apt-get install -y docker.io
                                    fi

                                    sudo systemctl enable --now docker

                                    sudo docker pull $DOCKER_IMAGE:$BUILD_NUMBER

                                    sudo docker rm -f java-demo || true

                                    sudo docker run -d \
                                        --name java-demo \
                                        --restart unless-stopped \
                                        -p 8080:8080 \
                                        $DOCKER_IMAGE:$BUILD_NUMBER

                                    sudo docker ps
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
            echo 'SUCCESS: Application built, pushed and deployed to AWS EC2!'
        }
        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }
    }
}
