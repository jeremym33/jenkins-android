pipeline {
    agent any

    environment {
        // Android SDK — adjust path to match your Jenkins agent
        ANDROID_HOME = '/opt/android-sdk'
        PATH         = "${env.ANDROID_HOME}/platform-tools:${env.ANDROID_HOME}/tools:${env.PATH}"

        // JMeter — adjust path to match your Jenkins agent
        JMETER_HOME  = '/opt/apache-jmeter'

        // Test output directories (relative to workspace)
        JMETER_RESULTS_DIR = 'jmeter/results'
        JMETER_REPORT_DIR  = 'jmeter/report'
    }

    parameters {
        // Override these at build time to point at a real backend
        string(name: 'API_HOST',     defaultValue: 'jsonplaceholder.typicode.com', description: 'API host under test')
        string(name: 'API_PORT',     defaultValue: '443',                          description: 'API port')
        string(name: 'API_PROTOCOL', defaultValue: 'https',                        description: 'http or https')
        string(name: 'THREADS',      defaultValue: '5',                            description: 'Number of concurrent virtual users')
        string(name: 'RAMPUP',       defaultValue: '10',                           description: 'Ramp-up period in seconds')
        string(name: 'LOOPS',        defaultValue: '3',                            description: 'Number of test iterations per thread')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    stages {

        // ------------------------------------------------------------------
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // ------------------------------------------------------------------
        stage('Build Android APK') {
            steps {
                sh 'chmod +x ./gradlew'
                sh './gradlew assembleDebug --no-daemon --stacktrace'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'app/build/outputs/apk/debug/*.apk', fingerprint: true
                }
            }
        }

        // ------------------------------------------------------------------
        stage('Unit Tests') {
            steps {
                sh './gradlew test --no-daemon'
            }
            post {
                always {
                    junit testResults: 'app/build/test-results/**/*.xml', allowEmptyResults: true
                }
            }
        }

        // ------------------------------------------------------------------
        stage('JMeter API Tests') {
            steps {
                // Clean previous results so the HTML report generator starts fresh
                sh "rm -rf ${JMETER_RESULTS_DIR} ${JMETER_REPORT_DIR}"
                sh "mkdir -p ${JMETER_RESULTS_DIR} ${JMETER_REPORT_DIR}"

                sh """
                    ${JMETER_HOME}/bin/jmeter -n \\
                        -t jmeter/test-plans/api-test-plan.jmx \\
                        -l ${JMETER_RESULTS_DIR}/results.jtl \\
                        -e -o ${JMETER_REPORT_DIR} \\
                        -Jbase.host=${params.API_HOST} \\
                        -Jbase.port=${params.API_PORT} \\
                        -Jbase.protocol=${params.API_PROTOCOL} \\
                        -Jthreads=${params.THREADS} \\
                        -Jrampup=${params.RAMPUP} \\
                        -Jloops=${params.LOOPS}
                """
            }
            post {
                always {
                    // Archive the raw JTL results
                    archiveArtifacts artifacts: "${JMETER_RESULTS_DIR}/*.jtl", allowEmptyArchive: true

                    // Publish the HTML dashboard report
                    publishHTML(target: [
                        allowMissing         : false,
                        alwaysLinkToLastBuild: true,
                        keepAll              : true,
                        reportDir            : "${JMETER_REPORT_DIR}",
                        reportFiles          : 'index.html',
                        reportName           : 'JMeter Test Report',
                        reportTitles         : 'JMeter'
                    ])
                }
            }
        }

        // ------------------------------------------------------------------
        stage('Check Error Threshold') {
            steps {
                // Fail the build if the error rate exceeds 5%
                script {
                    def jtl = readFile("${JMETER_RESULTS_DIR}/results.jtl")

                    def lines     = jtl.readLines().drop(1)          // skip CSV header
                    def total     = lines.size()
                    def failures  = lines.count { it.contains(',false,') }

                    if (total == 0) {
                        error 'JMeter results file is empty — no requests were executed.'
                    }

                    def errorRate = (failures / total) * 100
                    echo "Total requests : ${total}"
                    echo "Failures       : ${failures}"
                    echo "Error rate     : ${String.format('%.2f', errorRate)}%"

                    if (errorRate > 5) {
                        error "Error rate ${String.format('%.2f', errorRate)}% exceeds the 5% threshold. Build failed."
                    }
                }
            }
        }
    }

    // ----------------------------------------------------------------------
    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'All stages passed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the JMeter report and logs above.'
        }
        unstable {
            echo 'Pipeline is unstable. Some tests may have failed.'
        }
    }
}
