pipeline {
    agent any

    tools {
        // Ensure 'Maven3' matches the Name configured in Jenkins Global Tool Configuration
        maven 'Maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/prtvenkat-ux/petclinic-Bella.git'
            }
        }

        stage('Build & Package') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                // Copies the generated WAR file to Tomcat's webapps directory
                sh 'cp target/*.war /opt/tomcat/webapps/petclinic.war'
            }
        }
    }

    post {
        success {
            echo 'PetClinic successfully built and deployed to Tomcat!'
        }
        failure {
            echo 'Pipeline failed. Check console output for errors.'
        }
    }
}
