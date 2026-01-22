pipeline {
    agent any // Specifies where the pipeline will run (any available agent/node)
    stages {
        stage('Build') {
            steps {
                echo 'Building the application...' // Echo is a built-in Pipeline step
                // Add your build commands here (e.g., 'sh "make build"')
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Add your test commands here (e.g., 'sh "make test"')
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                // Add your deployment commands here (e.g., 'sh "make deploy"')
            }
        }
    }
}
