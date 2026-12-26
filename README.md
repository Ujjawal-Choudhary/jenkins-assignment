
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Jenkins pipeline triggered successfully!'
                echo 'Branch: develop'
            }
        }

        stage('Pull Git Content') {
            steps {
                dir('git-content') {
                    checkout scm
                    echo 'Git content pulled successfully!'
                    sh 'pwd && ls -la'
                }
            }
        }
    }
}
