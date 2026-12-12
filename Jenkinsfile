pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Task: Build the code and package it into an artefact.'
                echo 'Tool: Maven (build automation tool for java)'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests to check individual functions, and integration tests to check components work together.'
                echo 'Tools: JUnit (unit tests), Selenium (integration tests)'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Task: Analyse the code for bugs, code smells and quality against industry standards.'
                echo 'Tool: SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Task: Scan the code and its dependencies for known vulnerabilities.'
                echo 'Tool: OWASP Dependency-Check'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy the application to a staging server.'
                echo 'Tool: AWS CodeDeploy to an AWS EC2 staging instance'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests in the staging environment, which mirrors production.'
                echo 'Tool: Selenium'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy the tested application to the production server.'
                echo 'Tool: AWS CodeDeploy to an AWS EC2 production instance'
            }
        }
    }
}
