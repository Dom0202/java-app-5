pipeline {
    agent {
        docker {
            image 'maven:3.9.4-eclipse-temurin-17'
            args '-u root'
        }
    }

    stages {
        stage('Checkout'){ steps{ checkout scm } }
        stage('Build & Test'){
            steps{ sh 'mvn clean test' }
        }
    }
}