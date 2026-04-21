pipline{
    stages{
        stage('Build & Push'){
            steps{
                sh 'docker build -t hishamkarunya/app5:latest .'
                sh 'docker push hishamkarunya/app5:latest'
            }
        }
    }
}