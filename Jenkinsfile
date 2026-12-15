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
        withCredentials([string(credentialsId: 'snyk-api-token', variable: 'SNYK_TOKEN')]) {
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
