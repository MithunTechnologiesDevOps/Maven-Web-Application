pipeline
{
    agent any

    tools
    {
        maven 'Maven_3.9.16'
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
    }
}