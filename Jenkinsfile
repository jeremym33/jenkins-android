#! groovy
import hudson.model.*
import hudson.plugins.ws_cleanup.*
import jenkins.model.*

def tools = load 'tools.groovy'

def call(body) {

    def pipelineParams = [:]
    body.resolveStrategy = Closure.DELEGATE_FIRST
    body.delegate = pipelineParams
    body()

    def slackResponse
    def jobAuthor = ""
    def jobAuthorEmail = ""
    def jobChanges = ""
    def version = ""
    def projectName = ""
    def flavor = ""

    def branch = (env.JOB_NAME.tokenize('/') as String[])[2]
    String nodeName = "android-sdk36"
    if (branch.startsWithAny("hotfix", "release")) {
        nodeName = "android-sdk36"
    }

    node(nodeName) {
        stage('Checkout') {
            properties([
                    buildDiscarder(
                            logRotator(
                                    artifactDaysToKeepStr: '',
                                    artifactNumToKeepStr: '',
                                    daysToKeepStr: '',
                                    numToKeepStr: '5')
                    ),
                    disableConcurrentBuilds()
            ])
            flavor = pipelineParams.flavor

            checkout scm

            wrap([$class: 'BuildUser']) {
                try {
                    jobAuthor = BUILD_USER.toString()
                    jobAuthorEmail = BUILD_USER_EMAIL.toString()
                    jobChanges = " - From Jenkins - Nothing changed"
                    echo "Build launched from Jenkins by ${jobAuthor} <${jobAuthorEmail}>"
                } catch (e) {
                    jobAuthor = sh(script: 'git show -s --pretty=%an', returnStdout: true).trim()
                    jobAuthorEmail = sh(script: 'git show -s --pretty=%ae', returnStdout: true).trim()
                    jobChanges = " - ${sh(script: "git log -n 1 --format='%s'", returnStdout: true).trim()}"
                    echo "Build launched from Git by ${jobAuthor}  <${jobAuthorEmail}>"
                }
            }

            scmSkip(deleteBuild: true, skipPattern: '.*\\[ci\\-skip\\].*')

            String lastCommit = sh(returnStdout: true, script: "git log -n1 --oneline --format=%s").trim()
            echo "lastCommit:${lastCommit}"
            if (lastCommit.contains('[ci-skip]')) {
                currentBuild.result = 'FAILURE'
                currentBuild.displayName = '[ci-skip]'
                echo 'Last commit contains [ci-skip]'
                throw new org.jenkinsci.plugins.workflow.steps.FlowInterruptedException(Result.ABORTED)
            }

            def allJob = env.JOB_NAME.tokenize('/') as String[]
            projectName = allJob[1]
            echo("allJob ${allJob}")

            flavor = pipelineParams.flavor

            version = sh(
                    script: "./gradlew properties -q | grep \"version:\" | awk '{print \$2}'",
                    returnStdout: true
            ).trim()
            sh "echo Building project in version: $version"

            slackResponse = tools.notifySlackStatus('STARTED', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
        }

        stage('Clean') {
            try {
                sh("./gradlew clean --no-configuration-cache")
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            }
        }

        stage('Build') {
            try {
                if (flavor == 'Qal') {
                    sh("./gradlew --stacktrace -Dhttp.proxyHost=10.118.8.10 -Dhttp.proxyPort=3128 -Dhttps.proxyHost=10.118.8.10 -Dhttps.proxyPort=3128 buildIntDebug buildQalDebug --no-configuration-cache")
                } else {
                    sh("./gradlew --stacktrace -Dhttp.proxyHost=10.118.8.10 -Dhttp.proxyPort=3128 -Dhttps.proxyHost=10.118.8.10 -Dhttps.proxyPort=3128 build${flavor}Debug --no-configuration-cache")
                }
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            }
        }

        stage('Unit Test') {
            try {
                if (flavor == 'Qal') {
                    sh("./gradlew testIntDebugUnitTest testQalDebugUnitTest --no-configuration-cache")
                } else {
                    sh("./gradlew test${flavor}DebugUnitTest --no-configuration-cache")
                }
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            } finally {
                junit(
                    testResults: '**/build/test-results/**/TEST-*.xml',
                    allowEmptyResults: false
                )
                publishHTML(target: [
                    allowMissing         : true,
                    alwaysLinkToLastBuild: true,
                    keepAll              : true,
                    reportDir            : 'app/build/reports/tests',
                    reportFiles          : 'index.html',
                    reportName           : 'Unit Test Report'
                ])
            }
        }

        stage('Device Check') {
            try {
                def deviceList = sh(
                    script: "adb devices | grep -E '\\bdevice\\b' | grep -v 'List of devices'",
                    returnStdout: true
                ).trim()

                if (!deviceList) {
                    error("No authorized device found. Connect a device and ensure USB debugging is enabled.")
                }
                echo "Devices ready:\n${deviceList}"

                // Wake + unlock screen
                sh("adb shell input keyevent 224")   // KEYCODE_WAKEUP
                sh("adb shell input keyevent 82")    // KEYCODE_MENU (unlock)

                // Clear old logcat and start capturing
                sh("adb logcat -c")
                sh("adb logcat -v threadtime > build/logcat.log &")
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            }
        }

        stage('Instrumented Test') {
            try {
                if (flavor == 'Qal') {
                    sh("./gradlew connectedIntDebugAndroidTest connectedQalDebugAndroidTest --no-configuration-cache")
                } else {
                    sh("./gradlew connected${flavor}DebugAndroidTest --no-configuration-cache")
                }
                sh("./gradlew --stacktrace debugCoverage --no-configuration-cache")
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            } finally {
                sh("pkill -f 'adb logcat' || true")
                junit(
                    testResults: '**/build/outputs/androidTest-results/**/*.xml',
                    allowEmptyResults: false
                )
                publishHTML(target: [
                    allowMissing         : true,
                    alwaysLinkToLastBuild: true,
                    keepAll              : true,
                    reportDir            : 'app/build/reports/coverage',
                    reportFiles          : 'index.html',
                    reportName           : 'Coverage Report'
                ])
                archiveArtifacts(artifacts: 'build/logcat.log', allowEmptyArchive: true)
            }
        }

        stage('JMeter Performance Test') {
            try {
                // Run JMeter in CLI (non-GUI) mode
                sh """
                    jmeter -n \
                        -t tests/jmeter/test-plan.jmx \
                        -l build/jmeter-results/results.jtl \
                        -e -o build/jmeter-results/report \
                        -j build/jmeter-results/jmeter.log
                """
            } catch (e) {
                currentBuild.result = 'UNSTABLE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            } finally {
                // Publish results with the Performance Plugin
                perfReport(
                    sourceDataFiles: 'build/jmeter-results/results.jtl',
                    errorUnstableThreshold: 5,    // mark UNSTABLE if error rate > 5%
                    errorFailedThreshold: 10,     // mark FAILURE  if error rate > 10%
                    ignoreFailedBuilds: false
                )
                publishHTML(target: [
                    allowMissing         : true,
                    alwaysLinkToLastBuild: true,
                    keepAll              : true,
                    reportDir            : 'build/jmeter-results/report',
                    reportFiles          : 'index.html',
                    reportName           : 'JMeter Report'
                ])
                archiveArtifacts(artifacts: 'build/jmeter-results/jmeter.log', allowEmptyArchive: true)
            }
        }

        stage('Publish') {
            try {
                if (flavor == 'Qal') {
                    sh "./gradlew clean assembleIntDebug assembleQalDebug --no-configuration-cache"
                } else {
                    sh "./gradlew clean assemble${flavor}Debug --no-configuration-cache"
                }
                sh "./gradlew publish --no-configuration-cache"

                currentBuild.result = 'SUCCESS'
                tools.notifySlackStatus('SUCCESS', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
            } catch (e) {
                currentBuild.result = 'FAILURE'
                tools.notifySlackStatus('BUILD_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                throw e
            }
        }

        stage('QualityCheck') {
            currentBuild.result = 'SUCCESS'
            tools.notifySlackStatus('SUCCESS', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)

            if (env.BRANCH_NAME == 'develop') {
                try {
                    withSonarQubeEnv('Sonar') {
                        sh("./gradlew lint${flavor}Debug sonar --no-configuration-cache --continue")
                    }

                    timeout(time: 10, unit: 'MINUTES') {
                        try {
                            def qg = waitForQualityGate(abortPipeline: false)
                            if (qg.status != 'OK') {
                                currentBuild.result = 'UNSTABLE'
                                echo "Pipeline aborted due to quality gate failure: ${qg.status}"
                                tools.notifySlackStatus('SONAR_QUALITY_GATE_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                            } else {
                                currentBuild.result = 'SUCCESS'
                                tools.notifySlackStatus('SUCCESS', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                            }
                        } catch (e) {
                            currentBuild.result = 'FAILURE'
                            tools.notifySlackStatus('FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                            throw e
                        }
                    }
                } catch (e) {
                    currentBuild.result = 'FAILURE'
                    tools.notifySlackStatus('SONAR_QUALITY_GATE_FAILURE', projectName, version, jobAuthor, jobAuthorEmail, jobChanges, pipelineParams, slackResponse)
                    throw e
                }
            }
        }
    }
}
