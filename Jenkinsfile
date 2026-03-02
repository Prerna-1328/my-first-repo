pipeline {
    agent any

    stages {
        stage('Fetching file') {
            steps {
                git "https://github.com/Prerna-1328/Sample-Java-Project"          
                
            }
        }
          stage('Build') {
            steps {
                echo 'Building Project..'
                bat 'javac Hello.java'
            }
        }
          stage('Executing ') {
            steps {
                echo 'Executing Program'
                bat 'java Hello'
            }
        }
    }
    post {
        success{
            echo 'Pipeline executed successfullyyy'
        }
        failure{
            echo 'Pipeleine Failed to load'
        }
    }
}
