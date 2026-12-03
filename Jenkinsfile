pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_PROJECT_KEY = 'simple-calculator1'
        SONAR_PROJECT_NAME = 'simple calculator1'
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Validating Maven project'
                bat 'mvn validate'
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Maven project'
                bat 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                echo 'Running JUnit tests'
                bat 'mvn test'
            }
        }

        stage('Maven Package') {
            steps {
                echo 'Creating JAR package'
                bat 'mvn package -DskipTests'
            }
        }

        stage('SonarQube Authentication') {
            steps {
                echo 'Validating SonarQube token'
                withCredentials([
                    string(
                        credentialsId: 'FINALLLL',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    bat '''
                        curl.exe -sS -u "%SONAR_TOKEN%:" ^
                        %SONAR_HOST_URL%/api/authentication/validate
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube static code analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    withCredentials([
                        string(
                            credentialsId: 'FINALLLL',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn sonar:sonar ^
                            -Dsonar.host.url=%SONAR_HOST_URL% ^
                            -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                            -Dsonar.projectName="%SONAR_PROJECT_NAME%" ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }

        stage('Archive JAR') {
            steps {
                echo 'Archiving generated JAR artifact'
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
                testResults: '**/target/surefire-reports/*.xml',
                allowEmptyResults: true
            )
        }

        success {
            echo 'SUCCESS: Build, tests, and SonarQube analysis completed!'
        }

        failure {
            echo 'FAILED: Pipeline failed. Check Jenkins Console Output.'
        }

        cleanup {
            echo 'Pipeline execution completed.'
        }
    }
}
