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

        // stage('SonarQube analysis') {
        //     environment {
        //       SCANNER_HOME = tool 'sonar-8.5'
        //     }
        //     steps {
        //         withSonarQubeEnv(installationName: 'sonarqube') {
        //             sh "$SCANNER_HOME/bin/sonar-scanner"
        //         }
                    
        //     }
        // } 
        // stage('SQuality Gate') {
        //     steps {
        //         script {
        //            timeout(time: 1, unit: 'MINUTES') {
        //            waitForQualityGate abortPipeline: true
        //            }

        //         }
                
        //     }
        // }

       
        stage('Dependabot Security Check') {
            steps {
                script {
                    withCredentials([
                        string(credentialsId: 'github_auth', variable: 'GITHUB_TOKEN')
                    ]) {
                        def alertsJson = sh(
                            returnStdout: true,
                            script: '''
                                curl --silent --show-error --fail \
                                -H "Accept: application/vnd.github+json" \
                                -H "Authorization: Bearer $GITHUB_TOKEN" \
                                -H "X-GitHub-Api-Version: 2026-03-10" \
                                "https://api.github.com/repos/SRINUNAIK208/catalogue-unit-test/dependabot/alerts?state=open&severity=critical,high&per_page=100"
                            '''
                        ).trim()

                        def alerts = readJSON text: alertsJson

                        if (alerts.size() > 0) {
                            echo "CRITICAL Dependabot vulnerabilities found:"

                            alerts.each { alert ->
                                echo """
                                Alert Number: ${alert.number}
                                Package: ${alert.dependency.package.name}
                                Severity: ${alert.security_advisory.severity}
                                Summary: ${alert.security_advisory.summary}
                                URL: ${alert.html_url}
                                """
                            }

                            error "Build failed: Critical Dependabot vulnerabilities detected!"
                        } else {
                            echo "No open Critical Dependabot vulnerabilities found."
                        }
                    }
                }
            }
        }


        stage('Build the docker image'){
            steps{
                script {
                 
                    sh """
                     
                       docker build -t 388343452532.dkr.ecr.us-east-1.amazonaws.com/roboshop/catalogue .
                    """
                   }
                }
            }
        }
        stage('scan the image using trivy'){
            steps{
                script {
                    sh """
                         trivy image \
                            --scanners vuln \
                            --pkg-types os \
                            --severity HIGH,CRITICAL \
                            --quiet \
                            --exit-code 1 \
                            --format table \
                            388343452532.dkr.ecr.us-east-1.amazonaws.com/roboshop/catalogue:latest
                     """
                }
            }
        }
         stage('Build the docker image'){
            steps{
                script {
                   withAWS(credentials: 'aws-auth', region: 'us-east-1'){
                    sh """
                       aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 388343452532.dkr.ecr.us-east-1.amazonaws.com
                       docker push 388343452532.dkr.ecr.us-east-1.amazonaws.com/roboshop/catalogue:latest
                    """
                   } 
                }
            }
        }

        
    }
}
