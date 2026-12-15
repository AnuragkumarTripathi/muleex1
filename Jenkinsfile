pipeline {
  agent any
  tools { maven 'Maven_3_9' }
  parameters {
    booleanParam(name: 'DEPLOY_LOCAL', defaultValue: false,
                 description: 'Deploy to a Mule runtime installed inside the Jenkins container (/opt/mule)')
  }
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/AnuragkumarTripathi/muleex1.git'
      }
    }
    stage('Build') {
      steps {
        sh 'mvn clean package -DskipMunitTests'
      }
    }
    stage('Archive jar') {
      steps {
        archiveArtifacts artifacts: 'target/*-mule-application.jar', fingerprint: true
      }
    }
    stage('Snyk scan') {
      steps {
        withCredentials([string(credentialsId: 'snyk-token', variable: 'snyk_uat.1fcad39e.eyJlIjoxNzk3NTI5MTQwLCJoIjoic255ay5pbyIsImoiOiJBYUo2eWxNN0RCaEtFUFVPLWxockl3IiwicyI6IlUwem91alQ2U0RlY2tnZkpYNDJWMmciLCJ0aWQiOiJBQUFBQUFBQUFBQUFBQUFBQUFBQUFBIn0.EvKAaTkJEiup-RCG96uBvScvWW5xZ3l-YGlVh94HFxe2BfM50e3pFONWm2L4C2gyfUsROiuB9KGo4JFL9vDTAg')]) {
          sh '''
            set -e
            ARCH=$(uname -m)
            if [ "$ARCH" = "aarch64" ] || [ "$ARCH" = "arm64" ]; then
              BIN=snyk-linux-arm64
            else
              BIN=snyk-linux
            fi
            mkdir -p .snyk-bin
            curl -sSfL "https://static.snyk.io/cli/latest/$BIN" -o .snyk-bin/snyk
            chmod +x .snyk-bin/snyk
            .snyk-bin/snyk --version

            # Exit code 0 = clean, 1 = vulnerabilities found, 2 = scan failed, 3 = no supported project
            .snyk-bin/snyk test --file=pom.xml \
              --severity-threshold=high \
              --json-file-output=snyk-report.json
          '''
        }
      }
      post {
        always {
          archiveArtifacts artifacts: 'snyk-report.json', allowEmptyArchive: true
        }
      }
    }
    stage('Deploy to local Mule (optional)') {
      when { expression { return params.DEPLOY_LOCAL } }
      steps {
        sh '''
          mvn deploy -DmuleDeploy -DskipMunitTests -Plocal \
            -Dmule.home=/opt/mule \
            -Dmule.version=4.6.0
          sleep 20
          curl -s http://localhost:8081/hello
        '''
      }
    }
  }
}
