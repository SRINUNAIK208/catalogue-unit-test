pipeline {
    agent {
        node {
          label 'ROBOSHOP'
        }
    }
    stages {
        stage('read the version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    def appVersion = packageJson.version
                    echo "Version: ${appVersion}"

                }

            }
           
        }
        stage('install dependencies'){
           steps {
               script {
                  sh """
                    npm install
                  """
                  
                }
           }
        }

        stage('unit test'){
           steps {
               script {
                  sh """
                    npm test
                  """
               }
           }
        }

        stage('SonarQube analysis') {
            environment {
              SCANNER_HOME = tool 'sonar-8.5'
            }
            steps {
                withSonarQubeEnv(installationName: 'sonarqube') {
                    sh "$SCANNER_HOME/bin/sonar-scanner"
                }
                    
            }
        }
        // stage('SQuality Gate') {
        //     steps {
        //         script {
        //            timeout(time: 1, unit: 'MINUTES') {
        //            waitForQualityGate abortPipeline: true
        //            }

        //         }
                
        //     }
        // }
        // stage('Build the docker image'){
        //     steps{
        //         script {
        //             docker build 
        //         }
        //     }
        // }

        
    }
}
