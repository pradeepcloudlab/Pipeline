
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
