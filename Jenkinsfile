pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Code already pulled from GitHub repository!'
                // We don't need another git step here - SCM checkout already gave us the code
                sh 'ls -la'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'npm install'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'npm test'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                sh 'echo "Application deployed successfully!"'
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
