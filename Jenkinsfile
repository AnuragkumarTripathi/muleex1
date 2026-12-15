pipeline {
  agent any
  tools { maven 'Maven_3_9' }
  parameters {
    booleanParam(name: 'DEPLOY_LOCAL', defaultValue: false,
                 description: 'Deploy to a Mule runtime installed inside the Jenkins container (MULE_HOME below)')
  }
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/AnuragkumarTripathi/muleex1.git'
      }
    }
    stage('Build') {
      steps {
        sh 'mvn -f pom-local.xml clean package -DskipMunitTests'
      }
    }
    stage('Archive jar') {
      steps {
        archiveArtifacts artifacts: 'target/*-mule-application.jar', fingerprint: true
      }
    }
    stage('Deploy to local Mule (optional)') {
      when { expression { return params.DEPLOY_LOCAL } }
      steps {
        sh '''
          mvn -f pom-local.xml deploy -DmuleDeploy -DskipMunitTests \
            -Dmule.home=/opt/mule \
            -Dmule.version=4.6.0
          sleep 20
          curl -s http://localhost:8081/hello
        '''
      }
    }
  }
}
