node{

def mavenHome = tool name: 'maven3.10.1'

stage('CheckOutCode'){
git branch: 'development', credentialsId: '448c64a3-75b0-4a2d-80a2-6f600ed792af', url: 'https://github.com/MithunTechnologiesDevOps/Maven-Web-Application.git'
}

stage('Build'){
sh "${mavenHome}/bin/mvn clean package"
}

stage('ExecuteSonarQubeReport'){
sh "${mavenHome}/bin/mvn clean sonar:sonar"
}

stage('UploadArficatsIntoNexus'){
sh "${mavenHome}/bin/mvn clean deploy"
}

stage('DeployAppIntoTomcatServer'){
sshagent(credentials: ['25634ecd-bad5-4adc-a0d5-fab773505c3d'], executable: '') {
sh "scp -o StrictHostKeyChecking=no target/maven-web-application.war ec2-user@172.31.10.126:/opt/tomcat/webapps/"   
}
}

}
