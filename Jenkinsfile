pipeline
{
    agent any

    tools
    {
        maven 'Maven_3.9.16'
    }

    environment
    {
        buildNumber = "${BUILD_NUMBER}"
    }

    stages
    {
        stage('Git Checkout')
        {
            steps()
            {
                git branch: 'DevOpsAugust2026', url: 'https://github.com/MithunTechnologiesDevOps/Maven-Web-Application.git'
            }
        }

        stage('Build Maven Project')
        {
            steps()
            {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image')
        {
            steps()
            {
                sh 'docker build -t mithuntechnologies/login-service:${buildNumber} .'
            }
        }

        stage('Authenticate and Push Docker Image')
        {
            steps()
            {
               withCredentials([string(credentialsId: 'Docker_Hub_Password', variable: 'Docker_Hub_Password')])
               {
                    sh 'docker login -u mithuntechnologies -p ${Docker_Hub_Password}'
               }
               sh 'docker push mithuntechnologies/login-service:${buildNumber}'
            }
        }

        stage('Remove Docker Image Locally in Jenkins')
        {
            steps()
            {
                sh 'docker rmi -f mithuntechnologies/login-service:${buildNumber}'
            }
        }

        stage('Deploy Micro Service to Deployment Server Tomcat')
        {
            steps()
            {
                sshagent(credentials: ['DeploymentServer_SSH'])
                {
                    sh "ssh -o StrictHostKeyChecking=no ubuntu@15.206.149.9 docker rm -f maven-container || true"
                    sh "ssh -o StrictHostKeyChecking=no ubuntu@15.206.149.9 docker run -d --name maven-container -p 8080:8080 mithuntechnologies/login-service:${buildNumber}"
                }
            }
        }
    }
}