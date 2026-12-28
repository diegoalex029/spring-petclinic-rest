pipeline {
    agent any
    tools{
        maven 'maven3.9.16'
    }
    triggers{
        githubPush()
    }
    stages {
        // stage('Checkout SCM'){
        //     steps{
        //         git url: 'https://github.com/diegoalex029/spring-petclinic-rest.git', branch: 'main'
        //     }
        // }
        stage('compile'){
            steps{
                echo 'Compile'
                sh 'mvn clean compile -B -ntp '
            }
        }
        stage('test'){
            steps{
                echo 'Test'
                sh 'mvn test -B -ntp '
            }
            post{
                success{
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('package'){
            steps{
                echo 'Build'
                sh 'mvn package -DskipTests -B -ntp '
            }
        }
    }
    post{
        success{
            echo 'Pipeline completed successfully! :)'
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
        cleanup{
            echo 'Cleaning up...'
            cleanWs()
        }
    }
}