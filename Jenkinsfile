cd ~/smk-automations

cat > Jenkinsfile <<'EOF'
pipeline {
    agent any

    stages {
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

        stage('Export Container') {
            steps {
                sh '''
                    rm -f smk-image.tar
                    podman save --format docker-archive \
                        -o smk-image.tar \
                        smk-automations:jenkins-${BUILD_NUMBER}
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    trivy image --input smk-image.tar \
                        --exit-code 1 \
                        --severity HIGH,CRITICAL
                '''
            }
        }
    }

    post {
        success {
            echo 'SMK Automations pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the logs.'
        }
    }
}
EOF
