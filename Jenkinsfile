pipeline {
  agent any

  environment {
    DOCKER_IMAGE = 'wolfaman0/apache-website:latest'
  }

  stages {
    stage('Run Ansible Playbook') {
      steps {
        ansiblePlaybook(
          credentialsId: 'ansible-ssh',
          inventory: 'inventory.ini',
          playbook: 'apache.yml',
          extras: '--ssh-extra-args="-o StrictHostKeyChecking=no"'
        )
      }
    }

    stage('Build and Push Docker Image') {
      steps {
        script {
          docker.withRegistry('https://index.docker.io/v1/', 'docker') {
            def customImage = docker.build("${DOCKER_IMAGE}")
            customImage.push()
          }
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh 'kubectl apply -f deployment.yml'
          sh 'kubectl apply -f service.yml'
        }
      }
    }
  }
}
