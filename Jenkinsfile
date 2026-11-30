pipeline {
    agent {
        docker {
            image 'semgrep/semgrep:1.100.0'   // подставьте версию, которую используете
            args '--entrypoint= -e HOME=/tmp -e SEMGREP_IN_DOCKER=0'
        }
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    environment {
        REPORT = 'semgrep-report.json'
        SCAN_PATHS = '.'
    }

    stages {
        stage('Semgrep Scan (OWASP Top 10 + custom rules)') {
            steps {
                sh 'git config --global --add safe.directory "$PWD" || true'
                sh 'semgrep --version'

                script {
                    // Exit code 1 = findings, 2+ = Semgrep failed
                    int rc = sh(returnStatus: true, script: '''
                        semgrep scan \
                          --config p/owasp-top-ten \
                          --config my-rules.yaml \
                          --metrics=off \
                          --error \
                          --verbose \
                          --json -o "$REPORT" \
                          $SCAN_PATHS
                    ''')
                    if (rc == 1) {
                        unstable('Semgrep found issues')
                    } else if (rc != 0) {
                        error("Semgrep failed with exit code ${rc}")
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'semgrep-report.json', allowEmptyArchive: true, fingerprint: true
        }
    }
}
