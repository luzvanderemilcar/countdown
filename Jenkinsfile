pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building HTML JavaScript project...'

                script {
                    if (isUnix()) {
                        sh '''
                            mkdir -p dist
                            cp index.html dist/
                            cp -r css js dist/
                        '''
                    } else {
                        bat '''
                            if not exist dist mkdir dist
                            copy index.html dist\\
                            xcopy css dist\\css\\ /E /I /Y
                            xcopy js dist\\js\\ /E /I /Y
                        '''
                    }
                }
            }
        }

        stage('Verify') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'test -f dist/index.html'
                    } else {
                        bat 'if not exist dist\\index.html exit /b 1'
                    }
                }
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/**',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Build successful!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}