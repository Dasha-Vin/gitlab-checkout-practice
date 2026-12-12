pipeline {
    agent { label 'linux-python' }

    stages {
        stage('Проверить сумму заказа') {
            steps {
                sh 'rm -f report.xml'
                sh 'python3 -m pytest -q test_checkout.py --junitxml=report.xml'
            }
            post {
                always {
                    junit 'report.xml'
                }
            }
        }
    }
}
