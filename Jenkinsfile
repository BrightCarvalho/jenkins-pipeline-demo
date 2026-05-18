pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Stage 1: Build'
                echo 'Tool: Maven'
                echo 'Compiling and packaging the application using Maven (mvn clean package).'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2: Unit and Integration Tests'
                echo 'Tools: JUnit (unit tests), TestNG (integration tests)'
                echo 'Running unit tests to verify individual components and integration tests to verify component interactions.'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Stage 3: Code Analysis'
                echo 'Tool: Checkstyle'
                echo 'Analysing source code for style violations and ensuring it meets industry coding standards.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Stage 4: Security Scan'
                echo 'Tool: OWASP Dependency-Check'
                echo 'Scanning project dependencies for known CVEs and security vulnerabilities.'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5: Deploy to Staging'
                echo 'Tool: AWS CLI / Ansible'
                echo 'Deploying the packaged application to the AWS EC2 staging instance.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6: Integration Tests on Staging'
                echo 'Tool: Selenium / Postman (Newman)'
                echo 'Running integration and end-to-end tests on the staging environment to simulate production behaviour.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Stage 7: Deploy to Production'
                echo 'Tool: AWS CLI / Ansible'
                echo 'Deploying the verified application to the AWS EC2 production instance.'
            }
        }

    }
}
