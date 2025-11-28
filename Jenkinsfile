pipeline {
    agent any    // Runs on any available agent

    stages {

        stage('Clone') {
            steps {
                echo "Cloning the repository..."
                git branch: 'main',
                    url: 'https://github.com/your-username/your-repo.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building the project..."
                sh 'ls -la'   // Linux/macOS command
                // For Windows use: bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // Example: sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
                // Example: sh './deploy.sh'
            }
        }
    }
}
