
pipeline {

    agent any

    environment {
        APP_NAME = 'java-war-app'
        IMAGE_NAME = 'java-war-app'
        APP_PORT = '8080'
    }

    stages {

        // 1. Checkout source code
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Build Docker image
        stage('Docker Build') {
            steps {
                echo 'Building Java WAR Docker image...'

                sh """
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                """
            }
        }

        // 3. Deploy application
        stage('Deploy') {
            when {
                branch 'main'
            }

            steps {
                echo 'Deploying application...'

                sh """
                    docker stop ${APP_NAME} || true

                    docker rm ${APP_NAME} || true

                    docker run -d \
                        --name ${APP_NAME} \
                        --restart unless-stopped \
                        -p ${APP_PORT}:8080 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }

        // 4. Verify deployment
        stage('Verify Deployment') {
            when {
                branch 'main'
            }

            steps {
                sh '''
                    for i in $(seq 1 30); do
                        if curl -fsS http://localhost:8080/ > /dev/null; then
                            echo "Application deployed successfully!"
                            exit 0
                        fi

                        sleep 5
                    done

                    docker logs java-war-app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }

        failure {
            echo 'Build or deployment failed!'
        }
    }
}
