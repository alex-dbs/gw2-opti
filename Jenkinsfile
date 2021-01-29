def uuid = UUID.randomUUID().toString()
def serverImg

pipeline {

    options {
        buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '30'))
        ansiColor('xterm')
    }

    agent any

    stages {

        stage('Build image') {
            steps {
                script {
                    sh "docker build -t akelo/gw2-opti:${uuid} ."
                }
            }
        }

        stage('Push images') {
            steps {
                script {
                    sh "docker tag akelo/gw2-opti:${uuid} registry.loki-ohana.tk/akelo/gw2-opti:${env.BRANCH_NAME}"
                }
            }
        }
    }
    post {
        always {
            sh "docker rmi --force akelo/akelo/gw2-opti:${uuid} || :"
        }
    }
}