pipeline {
    agent any
    tools{
        maven 'maven3.9.16'
    }
    stages {
        // stage('Checkout SCM'){
        //     steps{
        //         git url: 'https://github.com/diegoalex029/spring-petclinic-rest.git', branch: 'main'
        //     }
        // }
        stage('build'){
            steps{
                echo 'Build'
                sh 'ls -la'
                sh 'mvn clean package -DskipTests -B -ntp '
            }
        }
    }
}