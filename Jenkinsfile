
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
                echo 'Checking out Java project from GitHub...'
                git branch: 'main',
                    credentialsId: 'github-private-repo',
                    url: 'https://github.com/pradeepcloudlab/Devops-java-demo.git'
            }
        }

        stage('Check Java Version') {
            steps {
                echo 'Checking Java and Maven versions...'
                sh '''
                    echo "JAVA_HOME=$JAVA_HOME"
                    java -version
                    javac -version
                    mvn -version
                '''
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Java application using Maven...'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Maven Test') {
            steps {
                echo 'Running JUnit tests using Maven...'
                sh '''
                    mvn test

                    echo "Checking test reports..."
                    ls -l target/surefire-reports/
                    cat target/surefire-reports/*.txt
                '''
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" \
                        -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'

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
                            -u "$DOCKER_USER" \
                            --password-stdin

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"
                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }

        success {
            echo 'SUCCESS: Build, tests, Docker build and Docker Hub push completed!'
        }

        failure {
            echo 'FAILURE: Please check the Jenkins console output.'
        }
    }
}
