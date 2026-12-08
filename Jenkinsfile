pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Verify Tools') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
stage('Deploy to Tomcat') {
    steps {
        sh '''
            test -f target/myjava-project-1.0.war

            cp target/myjava-project-1.0.war \
            /opt/tomcat/webapps/myjava-project-1.0.war.tmp

            mv /opt/tomcat/webapps/myjava-project-1.0.war.tmp \
            /opt/tomcat/webapps/myjava-project-1.0.war
        '''
    }
}


        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                             allowEmptyArchive: true
            echo 'Build successful!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}
