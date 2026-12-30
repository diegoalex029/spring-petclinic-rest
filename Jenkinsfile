pipeline {
    agent{
        docker {
            image 'maven:3.10.3-eclipse-temurin-21-noble'
        }
    }
    environment{
        MAVEN_OPTS = '-Dmaven.repo.local=$WORKSPACE/.m2/repository'
        SONAR_USER_HOME = '$WORKSPACE/.sonar'
    }
    //tools{
    //    maven 'maven3.9.16'
    //}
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
        stage('sonar'){
            steps{
                echo 'SonarQube Analysis'
                withSonarQubeEnv('sonarqube'){
                    sh 'env | sort'
                    script{
                        if(env.CHANGE_ID){
                            sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -B -ntp -Dsonar.pullrequest.key=$env.CHANGE_ID -Dsonar.pullrequest.branch=$env.CHANGE_BRANCH -Dsonar.pullrequest.base=$env.CHANGE_TARGET'
                        }else{
                            def branchName = GIT_BRANCH.replaceAll('origin/', '')
                            println "Branch name: ${branchName}"
                            sh "mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -B -ntp -Dsonar.branch.name=${branchName} -Dsonar.branch.target=${branchName}"
                        }
                    }
                }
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