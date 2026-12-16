
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-private-repo',
                    url: 'https://github.com/pradeepcloudlab/Devops-java-demo.git'
            }
        }

        stage('Check Java Version') {
            steps {
                sh '''
                    echo "JAVA_HOME=$JAVA_HOME"
                    echo "PATH=$PATH"

                    echo "Java executable:"
                    which java
                    java -version

                    echo "Java compiler:"
                    which javac
                    javac -version

                    echo "Maven Java version:"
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
                sh 'mvn test'
            }
        }
    }
}
