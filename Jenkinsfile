pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yatish-t/reviewapp.git'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                configFileProvider([configFile(fileId: 'maven-settings', variable: 'MAVEN_SETTINGS')]) {
                    sh 'mvn deploy -s $MAVEN_SETTINGS -DskipTests'
                }
            }
        }
    }

    post {
        success {
            slackSend(channel: '#builds', color: 'good', message: "✅ SUCCESS: ReviewApp #${env.BUILD_NUMBER} built, scanned, and published to Nexus!")
        }
        failure {
            slackSend(channel: '#builds', color: 'danger', message: "❌ FAILED: ReviewApp #${env.BUILD_NUMBER} failed. Check logs: ${env.BUILD_URL}")
        }
    }
}
