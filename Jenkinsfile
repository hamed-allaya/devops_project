pipeline {
  agent any
  tools { maven 'maven3'; jdk 'jdk21' }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build')    { steps { dir('backend') { sh 'mvn clean package -DskipTests' } } }
    stage('Test')     { steps { dir('backend') { sh 'mvn test' } } }
    stage('SonarQube') {
      steps {
        dir('backend') {
          withSonarQubeEnv('sonar-server') {
            sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=devops_project -Dsonar.projectName=devops_project'
          }
        }
      }
    }
    stage('Docker Build') { steps { sh 'docker compose -p projet build' } }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
            usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker compose -p projet push backend frontend'
        }
      }
    }
    stage('Deploy Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/k8s.yaml'
        sh 'kubectl rollout restart deployment/backend deployment/frontend'
        sh 'kubectl rollout status deployment/frontend --timeout=180s'
      }
    }
  }
}
