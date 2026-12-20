<<<<<<< HEAD

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Setup Environment') {
            steps {
                bat '''
                    if not exist .venv (
                        python -m venv .venv
                    )

                    .venv\\Scripts\\python.exe -m pip install -r requirements.txt
                '''
            }
        }

        stage('Run PyTest') {
            steps {
                bat '''
                    if not exist reports mkdir reports

                    .venv\\Scripts\\python.exe -m pytest --junitxml=reports\\results.xml --html=reports\\report.html --self-contained-html
                '''
            }
        }
    }

    post {
        always {
            junit testResults: 'reports/results.xml', allowEmptyResults: true
        }

        success {
            echo 'All pipeline stages completed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
=======

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Setup Environment') {
            steps {
                bat '''
                    if not exist .venv (
                        python -m venv .venv
                    )

                    .venv\\Scripts\\python.exe -m pip install -r requirements.txt
                '''
            }
        }

        stage('Run PyTest') {
            steps {
                bat '''
                    if not exist reports mkdir reports

                    .venv\\Scripts\\python.exe -m pytest --junitxml=reports\\results.xml --html=reports\\report.html --self-contained-html
                '''
            }
        }
    }

    post {
        always {
            junit testResults: 'reports/results.xml', allowEmptyResults: true
        }

        success {
            echo 'All pipeline stages completed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
>>>>>>> 476d286 (latest)
