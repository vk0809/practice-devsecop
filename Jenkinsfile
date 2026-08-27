pipeline {
    environment {
        IMAGE_NAME = "devsecops"
        IMAGE_TAG = ${BUILD_NUMBER}
    }
    tools {
        sonarQubeScanner 'SonarScanner'
    }

    stages {
        stage ("checkout") {
            steps {
                git branch: "main"
                    url: "https://github.com/vk0809/practice-devsecop.git"
            }
        }
        stage ("sonarqube analysis") {
            steps {
                withSonarQubeEnv("SonarQube") {
                    withCredentials([
                        string(
                            credentialsId: "token"
                            variable: "SONAR_TOKEN"
                        )
                    ])  {
                        sh '''
                            sonar-scanner \
                            -Dsonar.projectKey=devsecops \
                            -Dsonar.projectName=devsecops \
                            -Dsonar.sources=app \
                            -Dsonar.token=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }
        stage ("docker Build") {
            steps {
                sh '''
                    docker built -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }
        stage ("trivy scan") {
            steps {
                sh '''
                    trivy image \
                    --severity HIGH,CRITICAL \
                    $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
        stage ("docker login") {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "dockerhub-credentials",
                        usernameVariable: "DOCKER_USER",
                        passwordVariable: "DOCKER_PASS"
                    )
                ])  {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }
        stage ("docker push") {
            steps {
                sh '''
                    docker push $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }
    Post {
        success {
            echo "DOCKER IAMGE PUSHED SUCCESSFULL"
        }
        failure {
            echo "PIPELINE FAILED"
        }
    }
}
