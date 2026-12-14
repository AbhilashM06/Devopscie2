

pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Maven Validation') {
            steps {
                echo 'Validating Maven Project'
                bat 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Compiling and Running JUnit Tests'
                bat 'mvn clean package'
            }

            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml',
                          allowEmptyResults: true
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Performing SonarQube Analysis'

                withSonarQubeEnv('SonarQube-Local') {

                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {

                        bat '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=Devopscie2 -Dsonar.projectName=Devopscie2
                        '''
                    }
                }
            }
        }

        stage('Archive JAR') {
            steps {
                echo 'Archiving Generated JAR File'

                archiveArtifacts artifacts: 'target/*.jar',
                                 allowEmptyArchive: false
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Build, Tests, SonarQube Analysis and JAR Archiving Completed!'
        }

        failure {
            echo 'PIPELINE FAILED! Check Console Output.'
        }
    }
}
