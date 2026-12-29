pipeline {
 
   agent any
 
   stages {
 
       stage('Checkout') {
           steps {
               echo 'Getting source code from GitHub'
               checkout scm
           }
       }
 
       stage('Build') {
           steps {
               echo 'Building the website...'
 
               bat 'if exist index.html (echo Website file found) else (exit 1)'
           }
       }
 
       stage('Test') {
           steps {
               echo 'Running basic tests...'
 
               bat 'findstr /C:"Welcome to DevOps!" index.html'
           }
       }
 
       stage('Package') {
           steps {
               echo 'Packaging website...'
 
               bat 'if not exist dist mkdir dist'
               bat 'copy index.html dist\\index.html'
           }
       }
 
       stage('Deploy') {
           steps {
               echo 'Deploying website artifact...'
               echo 'Deployment package is ready!'
           }
       }
   }
 
   post {
       success {
           echo 'CI/CD Pipeline completed successfully!'
       }
 
       failure {
           echo 'Pipeline failed. Check the console output.'
       }
   }
}