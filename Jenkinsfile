pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'SMK Automations - Source Checkout'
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
                    echo "Website files validated successfully!"
                '''
            }
        }

        stage('Build Information') {
            steps {
                sh '''
                    echo "Project: SMK Automations"
                    git --version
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
