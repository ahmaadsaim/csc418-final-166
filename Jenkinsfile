pipeline {
    agent any

    environment {
        APP_NAME = 'shopcalc-166'
        APP_PORT = '8166'
        REG_NO = 'FA23-BSE-166'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Image Build') {
            steps {
                sh 'docker build -t "$APP_NAME:$BUILD_NUMBER" .'
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Deploy ShopCalc to EC2?', ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop "$APP_NAME" || true
                    docker rm "$APP_NAME" || true
                    docker run -d --name "$APP_NAME" \\
                        -p "$APP_PORT:8080" \\
                        -e REG_NO="$REG_NO" \\
                        "$APP_NAME:$BUILD_NUMBER"
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    actual_x5=$(curl -fsS "http://localhost:$APP_PORT/score?x=5")
                    test "$actual_x5" = '40'
                    actual_x10=$(curl -fsS "http://localhost:$APP_PORT/score?x=10")
                    test "$actual_x10" = '70'
                '''
            }
        }
    }

    post {
        success {
            echo 'ShopCalc deployment completed successfully.'
        }
        failure {
            echo 'ShopCalc pipeline or deployment failed.'
        }
        always {
            sh 'docker image prune -f'
        }
    }
}
