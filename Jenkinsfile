pipeline {
    agent any

    environment {
        APP_NAME = 'shopcalc-82'
        IMAGE    = "shopcalc-82:${BUILD_NUMBER}"
        REG_NO   = 'FA23-BSE-082'
        PORT     = '8082'
    }

    options {
        skipDefaultCheckout()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }
        stage('Approval') {
            options { timeout(time: 5, unit: 'MINUTES') }
            steps {
                input message: "Deploy build #${BUILD_NUMBER} to the server?", ok: 'Deploy'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP_NAME || true
                    docker run -d --name $APP_NAME -p $PORT:8080 \
                      -e REG_NO=$REG_NO $IMAGE
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    curl -fsS "http://localhost:$PORT/score?x=5" | grep -x 19
                    curl -fsS "http://localhost:$PORT/score?x=10" | grep -x 34
                '''
            }
        }
    }

    post {
        success { echo "SUCCESS: ${IMAGE} is running on port ${PORT}" }
        failure { echo 'FAILED: open the red stage and read its log' }
        always  { sh 'docker image prune -f || true' }
    }
}
