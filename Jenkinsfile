pipeline {
    agent any
    tools {
        maven "MAVEN_HOME"        
        jdk "JDK17"              
    environment {
        MAVEN_OPTS = "-Dmaven.test.failure.ignore=false"
    }
    stages {
        stage('Checkout') {
            steps {
                echo "Checking out source code..."
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo "Building project with Maven..."
                sh "mvn clean compile"
            }
        }
        stage('Unit Tests') {
            steps {
                echo "Running unit tests..."
                sh "mvn test"
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Package') {
            steps {
                echo "Packaging..."
                sh "mvn package -DskipTests"
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }
        stage('Static Code Analysis') {
            when {
                expression { fileExists('pom.xml') }
            }
            steps {
                echo "Running Maven checkstyle..."
                sh "mvn checkstyle:check || true"
            }
            post {
                always {
                    recordIssues enabledForFailure: true, tool: checkStyle(pattern: '**/target/checkstyle-result.xml')
                }
            }
        }
    }
    post {
        success {
            echo "Build Completed Successfully!"
        }
        failure {
            echo "Build Failed!"
        }
    }
}
