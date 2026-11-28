pipeline {
  agent any
  tools { maven 'maven3'; jdk 'jdk17' }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build')    { steps { dir('backend') { sh 'mvn clean package -DskipTests' } } }
    stage('Test')     { steps { dir('backend') { sh 'mvn test' } } }
  }
}
