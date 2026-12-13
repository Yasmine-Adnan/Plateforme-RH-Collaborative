pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        DOCKERHUB_USER = 'yasmineadnan'
        IMAGE_NAME     = "${DOCKERHUB_USER}/plateforme-rh"
        IMAGE_TAG      = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            agent {
                docker {
                    image 'mcr.microsoft.com/dotnet/sdk:9.0'
                    args '-v nuget-cache:/root/.nuget/packages'
                    reuseNode true
                }
            }
            steps {
                sh 'dotnet build PlateformeRHCollaborative.Web.sln -c Release'
            }
        }

        stage('Tests') {
            agent {
                docker {
                    image 'mcr.microsoft.com/dotnet/sdk:9.0'
                    args '-v nuget-cache:/root/.nuget/packages'
                    reuseNode true
                }
            }
            steps {
                sh 'dotnet test PlateformeRHCollaborative.Tests/PlateformeRHCollaborative.Tests.csproj -c Release --no-build --logger "junit;LogFileName=junit.xml" --results-directory TestResults'
            }
            post {
                always {
                    junit testResults: 'TestResults/*.xml', allowEmptyResults: false
                }
            }
        }

        stage('Analyse SonarQube') {
            agent {
                docker {
                    image 'mcr.microsoft.com/dotnet/sdk:9.0'
                    args '-v nuget-cache:/root/.nuget/packages -v sonar-cache:/root/.sonar'
                    reuseNode true
                }
            }
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        TOOLS=.sonar/tools
                        [ -x $TOOLS/dotnet-sonarscanner ] || dotnet tool install dotnet-sonarscanner --tool-path $TOOLS

                        $TOOLS/dotnet-sonarscanner begin \
                          /k:"Yasmine-Adnan_Plateforme-RH-Collaborative" \
                          /o:"yasmine-adnan" \
                          /d:sonar.host.url="https://sonarcloud.io" \
                          /d:sonar.token="$SONAR_TOKEN" \
                          /d:sonar.cs.opencover.reportsPaths="**/coverage.opencover.xml" \
                          /d:sonar.qualitygate.wait=true

                        dotnet build PlateformeRHCollaborative.Web.sln -c Release

                        dotnet test PlateformeRHCollaborative.Tests/PlateformeRHCollaborative.Tests.csproj -c Release --no-build \
                          --collect:"XPlat Code Coverage" --results-directory TestResults/coverage \
                          -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=opencover

                        $TOOLS/dotnet-sonarscanner end /d:sonar.token="$SONAR_TOKEN"
                    '''
                }
            }
        }

        stage('Image Docker') {
            steps {
                sh 'docker build --pull -t $IMAGE_NAME:$IMAGE_TAG -t $IMAGE_NAME:latest .'
            }
        }

        stage('Scan Trivy') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v trivy-cache:/root/.cache/ \
                      aquasec/trivy:0.58.1 image \
                      --skip-db-update --timeout 30m \
                      --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed \
                      --exit-code 1 \
                      $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Push Docker Hub') {
            options {
                retry(3)
                timeout(time: 40, unit: 'MINUTES')
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
                    sh 'docker push $IMAGE_NAME:latest'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo "Image publiée : ${IMAGE_NAME}:${IMAGE_TAG}"
        }
        failure {
            echo "Le pipeline a échoué : rien n'a été publié."
        }
    }
}