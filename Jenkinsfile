pipeline{
    agent any
    options{
        timestamps()
        timeout(time: 5, unit: "MINUTES")
    }
    stages{
        stage("make a directory"){
            options{
                retry(2)
            }
            steps{
                sh """
                if [ ! -d jenkins-pipeline ]; then
                    mkdir jenkins-pipeline
                else
                    echo "cant do it"
                fi
             """
            }
        }
        stage("add a file"){
            steps{
                sh "touch ~/jenkins-pipeline/file.txt"
            }
        }
    }
    post{
        always{
            archiveArtifacts artifacts: "~/jenkins-pipeline/*.txt", allowEmptyArchive: true
        }
    }
}