pipeline{
  agent any
    environment{
      REGISTRY="localhost:5000"
      IMAGE_NAME="abh-app"
    }
    stages{
      stage('Checkout'){
        steps{
          checkout scm
        }
      }
      stage('Application build and test'){
        steps{
          bat 'C:\\Users\\pmpka\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
        }
      }
      stage('Build and tag docker'){
        steps{
          bat 'docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} .'
        }
      }
      stage('Push image to docker'){
        steps{
          bat 'docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}'
        }
      }
    }
    post{
      success{
        echo 'pipeline succeeded image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} can be access locally in the registry'
      }
    }
   }
