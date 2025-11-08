pipeline {
  agent any

  options {
    timestamps()
    ansiColor('xterm')
    buildDiscarder(logRotator(numToKeepStr: '30'))
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    JAVA_HOME = "/opt/java/openjdk"
    PATH = "${JAVA_HOME}/bin:${PATH}"
    REGISTRY = "registry.example.com/org"
    DOCKER_BUILDKIT = "1"
    COSIGN_EXPERIMENTAL = "1"

    SBOM_DIR = "sbom"
    REPORT_DIR = "reports"

    SONAR_HOST_URL = "https://sonar.example.com"
    SONAR_PROJECT_KEY = "monorepo"

    KUBE_CONTEXT = "prod-cluster"
    HELM_RELEASE_PREFIX = "monorepo"
    PREVIEW_NAMESPACE_PREFIX = "preview-"

    MAX_CRITICAL_VULNS = "0"
    MAX_HIGH_VULNS = "5"
  }

  stages {

    stage('Checkout') {
      steps {
        deleteDir()
        checkout scm
        sh 'mkdir -p ${SBOM_DIR} ${REPORT_DIR}'
      }
    }

    stage('Resolve Services Matrix') {
      steps {
        script {
          SERVICES = ["payments", "search", "orders"]
          env.SERVICES_CSV = SERVICES.join(',')
          echo "services: ${env.SERVICES_CSV}"
        }
      }
    }

    stage('Build & Unit Test') {
      steps {
        script {
          sh '''
            for s in ${SERVICES_CSV//,/ }; do
              echo "[build] $s"
              mvn -pl $s -am -B clean test
            done
          '''
        }
      }
    }

    stage('SonarQube') {
      when { branch pattern: "main|release/.*", comparator: "REGEXP" }
      steps {
        withSonarQubeEnv('sonar') {
          sh '''
            mvn -B sonar:sonar               -Dsonar.projectKey=${SONAR_PROJECT_KEY}               -Dsonar.host.url=${SONAR_HOST_URL}
          '''
        }
      }
    }

    stage('Generate SBOM') {
      steps {
        sh '''
          for s in ${SERVICES_CSV//,/ }; do
            mvn -pl $s -am -B org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom               -Dcyclonedx.skip=false               -Dcyclonedx.outputDirectory=${SBOM_DIR}               -Dcyclonedx.projectName=$s
          done
        '''
      }
    }

    stage('Dependency & Image Scans') {
      steps {
        sh '''
          echo "run trivy/grype/snyk here using SBOM + built images"
          touch ${REPORT_DIR}/depscan.json
          touch ${REPORT_DIR}/imagescan.json
        '''
      }
    }

    stage('Fortify SAST') {
      when { branch pattern: "main|release/.*", comparator: "REGEXP" }
      steps {
        sh '''
          echo "fortify scan placeholder"
          touch ${REPORT_DIR}/fortify.txt
        '''
      }
    }

    stage('Black Duck OSS') {
      when { branch pattern: "main|release/.*", comparator: "REGEXP" }
      steps {
        sh '''
          echo "black duck scan placeholder"
          touch ${REPORT_DIR}/blackduck.json
        '''
      }
    }

    stage('Gating') {
      steps {
        script {
          echo "read reports and enforce CVE/license thresholds here"
        }
      }
    }

    stage('Build & Sign Images') {
      steps {
        script {
          sh '''
            for s in ${SERVICES_CSV//,/ }; do
              IMAGE=${REGISTRY}/${s}:${GIT_COMMIT}
              echo "build $IMAGE"
              docker build -t $IMAGE -f Dockerfile.$s .
              docker push $IMAGE
              echo "sign $IMAGE"
              cosign sign --yes $IMAGE || true
            done
          '''
        }
      }
    }

    stage('Preview Env') {
      when { not { branch 'main' } }
      steps {
        script {
          def ns = "${PREVIEW_NAMESPACE_PREFIX}${env.BRANCH_NAME.replaceAll('[^a-zA-Z0-9-]', '-').toLowerCase()}"
          echo "preview ns: ${ns}"
          sh '''
            kubectl create namespace ${ns} --dry-run=client -o yaml | kubectl apply -f -
          '''
        }
      }
    }

    stage('Blue/Green Deploy') {
      when { branch 'main' }
      steps {
        script {
          def color = (env.DEPLOY_COLOR == "blue") ? "green" : "blue"
          env.DEPLOY_COLOR = color
          echo "deploy color=${color}"
          sh '''
            echo "helm upgrade --install for color ${color}"
          '''
        }
      }
    }

    stage('Smoke Tests') {
      when { branch 'main' }
      steps {
        sh 'echo "run smoke tests against new color"'
      }
    }

    stage('Switch Traffic') {
      when { branch 'main' }
      steps {
        sh 'echo "patch ingress/gateway to send traffic to new color"'
      }
    }
  }

  post {
    failure {
      script {
        echo "on failure: rollback routing to previous color"
      }
    }
    always {
      archiveArtifacts artifacts: '${SBOM_DIR}/**/*, ${REPORT_DIR}/**/*', fingerprint: true, onlyIfSuccessful: false
    }
  }
}
