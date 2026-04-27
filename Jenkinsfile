pipeline {
    agent any

    stages {
        stage('Cleanup') {
            steps {
                echo 'Cleaning up old files...'
                sh 'rm -rf *'
            }
        }
        stage('Checkout') {
            steps {
                // This pulls your repo
                checkout scm
            }
        }
        stage('Quality Check') {
            steps {
                echo 'Checking if index.html exists...'
                sh 'test -f index.html'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Deploying to Apache Web Server...'
                // Copying the html file to the web server folder
                sh 'cp index.html /var/www/html/index.html'
            }
        }
    }
    post {
        success {
            echo 'Deployment Successful! Visit http://ansy.local to see your site.'
        }
        failure {
            echo 'Something went wrong. Check the logs!'
        }
    }
}
