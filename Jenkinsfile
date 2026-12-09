pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Website') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js
                    test -f Dockerfile
                    echo "Website validation successful"
                '''
            }
        }

        stage('Build Container') {
            steps {
                sh '''
                    podman build -t smk-automations:jenkins-${BUILD_NUMBER} .
                '''
            }
        }
stage('Security Scan') {
    steps {
        withEnv(['CONTAINER_HOST=unix:///run/user/966/podman/podman.sock']) {
            sh '''
                trivy image \
                --image-src podman \
                --exit-code 1 \
                --severity HIGH,CRITICAL \
                smk-automations:jenkins-${BUILD_NUMBER}
            '''
        }
    }
}
        
            }
        }
    }

    post {
        success {
            echo 'SMK Automations CI/CD checks passed!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
