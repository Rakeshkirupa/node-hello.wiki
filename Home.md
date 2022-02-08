Welcome to the node-hello wiki!

Jenkins

Pipeline
#! groovy
pipeline {
  agent any
  stages {
    stage('Build') {
        steps {
            script {
                    def today = new Date()
                    def yesterday = today - 1
                    def daybeforeyesterday = yesterday.previous()
                    println "Today: " + today.format("MM/dd/yyyy") + " && Yesterday: " +
                    yesterday.format("MM/dd/yyyy") + " && The Day before yesterday: " +
                    daybeforeyesterday.format("MM/dd/yyyy")
                }
            }
        }
    }
}

https://stackoverflow.com/questions/46822898/ip-address-of-localhost8080-in-webhooks-of-github-jenkins


CICD
1. GitHub project url
2. SCM
3. cd /Users/rakesh/Documents/jenkins/node-hello
    git pull
    PATH=/sbin:/usr/sbin:/usr/bin:/usr/local/bin
    pm2 restart index.js
4. ngrok  [ngrok http 8080]
5. Webhook integration

#! groovy
pipeline {
  agent any
  stages {
    stage('Git') {
        steps {
            sh '''
            #!/bin/bash
            echo "Deployement start"
            cd /Users/rakesh/Documents/jenkins/node-hello
            git pull
         '''
            }
        }
    stage('Deploy') {
        steps {
            sh '''
            cd /Users/rakesh/Documents/jenkins/node-hello
            PATH=/sbin:/usr/sbin:/usr/bin:/usr/local/bin
            pm2 restart index.js
         '''
            }
        }
    stage('Status') {
        steps {
            sh '''
            curl localhost:3000
         '''
            }
        }
    }
}




