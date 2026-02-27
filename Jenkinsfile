def COLOR_MAP = [
    SUCCESS: 'good',
    FAILURE: 'danger',
]

pipeline {
    agent any
    tools {
        maven 'maven3.9'
        jdk'JDK17'
    }
    stages{
        stage('Fetch code'){
            steps{
                git branch: 'atom', url: 'https://github.com/hkhcoder/vprofile-project.git'
            }
        }
        stage('text build'){
            steps{
                sh 'mvn install -DskipTests'
            }
            post{
                success{
                    echo "Archiving successful!"
                    archiveArtifacts artifacts: '**/target/*.war'
                }
            }
        }
                stage('unit test'){
            steps{
                sh 'mvn test'
            }
        }
                stage('checkstyle analysis'){
            steps{
                sh 'mvn checkstyle:checkstyle'
            }
        }
        stage('Sonar code analysis') {
            environment {
                scannerHome = tool 'Sonar6.2'
            }
            steps {
                withSonarQubeEnv('sonarserver') { 
                        sh ''' ${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=vprofile \
                            -Dsonar.projectName=vprofile \
                            -Dsonar.projectVersion=1.0 \
                            -Dsonar.sources=src/ \
                            -Dsonar.java.binaries=target/test-classes/com/visualpathit/account/controllerTest/ \
                            -Dsonar.junit.reportPaths=target/surefire-reports/ \
                            -Dsonar.jacoco.reportPaths=target/jacoco.exec \
                            -Dsonar.java.checkstyle.reportPaths=target/checkstyle-result.xml '''
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Upload to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3', 
                    protocol: 'http', 
                    nexusUrl: '172.31.6.171:8081', 
                    groupId: 'QA', 
                    version: "${env.BUILD_ID}-${env.BUILD_TIMESTAMP}", 
                    repository: 'vprofile-repo', 
                    credentialsId: 'nexuslogin', 
                    artifacts: [
                        [artifactId: 'vproapp',
                        classifier: '',
                        file: 'target/vprofile-v2.war',
                        type: 'war']
                    ]
                )
            }
        }

    }
    post {
        always {
            echo "Slack notification."
            slackSend (channel: '#social',
            color: COLOR_MAP[currentBuild.currentResult],
            message: "*${currentBuild.currentResult}:* job ${env.JOB_NAME} build ${env.BUILD_NUMBER} completed.")
        }
    }
}