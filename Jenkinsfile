pipeline {
    agent { label 'docker' }

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ahmedgamil/docker-reco -f Dockerfile.dev .'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    env.DOCKER_BUILDKIT = "1"
                    sh 'docker run -e CI=true ahmedgamil/docker-reco npm run test'
                }
            }
        }
    }
}

