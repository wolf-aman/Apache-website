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
        withCredentials([usernamePassword(
          credentialsId: 'docker',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh """
            docker build -t ${DOCKER_IMAGE} .
            echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
            docker push ${DOCKER_IMAGE}
          """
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
