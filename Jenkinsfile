pipeline {
  agent any
  triggers { pollSCM('* * * * *') }
  options { disableConcurrentBuilds() }
  environment { IMAGE = "shopcalc-50:${env.BUILD_NUMBER}" }
  stages {
    stage('Build') { steps { sh 'mvn -B clean compile' } }
    stage('Test') {
      steps { sh 'mvn -B test' }
      post { always { junit 'target/surefire-reports/*.xml' } }
    }
    stage('Package') {
      steps {
        sh 'mvn -B -DskipTests package'
        archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
      }
    }
    stage('Image') { steps { sh 'docker build -t "$IMAGE" .' } }
    stage('Approve') {
      steps { timeout(time: 10, unit: 'MINUTES') { input id: 'deploy-shopcalc', message: 'Deploy this build?' } }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f shopcalc-50 || true
          docker run -d --restart unless-stopped --name shopcalc-50 -p 8050:8080 -e REG_NO=SP22-BSE-050 "$IMAGE"
        '''
      }
    }
    stage('Smoke test') {
      steps {
        sh '''
          set -eu
          base=http://127.0.0.1:8050
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 "$base/health"
          test "$(curl -fsS "$base/score?x=5")" = 46
          test "$(curl -fsS "$base/score?x=-2")" = -3
        '''
      }
    }
  }
  post {
    success { echo 'Deployment passed both score checks.' }
    failure { echo 'Pipeline failed. Inspect the failed stage and running container.' }
    cleanup { sh 'docker image prune -af --filter label=project=shopcalc-50' }
  }
}

