
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven-3.10'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_PROJECT_KEY = 'maven-github-demo'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                echo 'Checking out Grade Calculator repository'

                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Grade Calculator project'

                bat 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                echo 'Running unit tests'

                bat 'mvn test'
            }
        }

        stage('Maven Package') {
            steps {
                echo 'Creating JAR package'

                bat 'mvn package'
            }
        }

        stage('SonarQube Authentication') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    bat '''
                        curl.exe -sS -u "%SONAR_TOKEN%:" ^
                        http://localhost:9000/api/authentication/validate
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    bat '''
                        mvn sonar:sonar ^
                        -Dsonar.host.url=%SONAR_HOST_URL% ^
                        -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                        -Dsonar.token=%SONAR_TOKEN%
                    '''
                }
            }
        }

        stage('Archive JAR') {
            steps {
                echo 'Archiving generated JAR file'

                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'target/surefire-reports/*.xml',
                allowEmptyResults: true
            )
        }

        success {
            echo 'SUCCESS: Grade Calculator CI pipeline completed!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        cleanup {
            echo 'Pipeline execution completed.'
        }
    }
}
