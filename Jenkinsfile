pipeline {
  agent any
  tools { maven 'Maven_3_9' }
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/AnuragkumarTripathi/muleex1.git'
      }
    }
    stage('Publish to Exchange') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'anypoint-creds',
                                          usernameVariable: 'ANYPOINT_USER',
                                          passwordVariable: 'ANYPOINT_PASS')]) {
          sh 'mvn -s settings.xml clean deploy -DskipMunitTests'
        }
      }
    }
    stage('Deploy to CloudHub 2.0') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'anypoint-creds',
                                          usernameVariable: 'ANYPOINT_USER',
                                          passwordVariable: 'ANYPOINT_PASS')]) {
          sh '''
            mvn -s settings.xml deploy -DmuleDeploy -DskipMunitTests \
              -Dmule.version=4.6.0 \
              -Danypoint.username="$ANYPOINT_USER" \
              -Danypoint.password="$ANYPOINT_PASS" \
              -Denv=Sandbox \
              -Dtarget=Cloudhub-US-East-2 \
              -Dappname=helloworld1 \
              -DvCore=0.1 -Dworkers=1
          '''
        }
      }
    }
  }
}
