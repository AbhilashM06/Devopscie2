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
                dir('practice_test-main') {
                    echo 'Validating Maven Project'
                    bat 'mvn validate'
                }
            }
        }

        stage('Build and Test') {
            steps {
                dir('practice_test-main') {
                    echo 'Compiling and Running JUnit Tests'
                    bat 'mvn clean package'
                }
            }
            post {
                always {
                    junit testResults: 'Devopscie02/target/surefire-reports/*.xml',
                          allowEmptyResults: true
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('Devopscie02') {
                    echo 'Performing SonarQube Analysis'

                    withSonarQubeEnv('SonarQube-Local') {
                        bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=Devopscie2 -Dsonar.projectName=Devopscie2'
                    }
                }
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'Devopscie02/target/*.jar',
                                 allowEmptyArchive: true
            }
        }
    }

    post {
        success {
            echo 'Build, JUnit and SonarQube Analysis Successful!'
        }

        failure {
            echo 'Pipeline Failed. Check Console Output.'
        }
    }
}