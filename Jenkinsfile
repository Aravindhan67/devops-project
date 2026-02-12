pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                // Declarative pipeline automatically checks out code
            }
        }

        stage('Build') {
            steps {
                echo 'Building Project...'
                echo 'Build Successful'
            }
        }

        stage('Project Check') {
            steps {
                echo 'Verifying project structure...'
                script {
                    if (fileExists('index.html')) {
                        echo 'index.html found'
                    } else {
                        error 'index.html not found!'
                    }

                    if (fileExists('styles.css')) {
                        echo 'styles.css found'
                    } else {
                        echo 'Warning: styles.css not found'
                    }
                }
            }
        }

        stage('Complete') {
            steps {
                echo 'Pipeline Execution Finished Successfully'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
        success {
            echo 'Build passed!'
        }
        failure {
            echo 'Build failed. Check console output.'
        }
    }
}
