pipeline {
    agent any
    triggers {
        pollSCM('* * * * *')
    }
    // Параметры запуска (появится кнопка "Собрать с параметрами")
    parameters {
           booleanParam(
               name: 'RUN_AUTOTESTS',
               defaultValue: true,
               description: 'Запустить автотесты перед выкаткой на Прод? (Снимите галочку для быстрого Hotfix)'
           )
           booleanParam(
               name: 'api',
               defaultValue: true,
               description: 'Запустить API тесты'
           )
           booleanParam(
               name: 'ui',
               defaultValue: true,
               description: 'Запустить UI тесты (Selenium)'
           )
           string(
               name: 'APP_BRANCH',
               defaultValue: 'master',
               description: 'Ветка приложения (Build-code)'
           )
           string(
               name: 'TEST_BRANCH',
               defaultValue: 'master',
               description: 'Ветка автотестов (Tests-code)'
           )
       }
    tools {
        maven 'maven jenkins'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Unit Tests') {
            steps {
                sh 'mvn clean test package'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Deploy to Stage (8081)') {
            steps {
                sh '''
                    #!/bin/bash
                    pkill -f "server.port=8081" || true
                    mkdir -p /tmp/stage-app
                    cp target/*.jar /tmp/stage-app/app.jar

                    BUILD_ID=dontKillMe JENKINS_NODE_COOKIE=dontKillMe setsid java -jar /tmp/stage-app/app.jar --server.port=8081 </dev/null >/tmp/stage-app/stage.log 2>&1 &

                    for i in $(seq 1 20); do
                        if curl -s http://localhost:8081 > /dev/null; then
                            echo "Stage (8081) успешно запущен!"
                            exit 0
                        fi
                        sleep 1
                    done

                    echo "Ошибка старта Stage:"
                    cat /tmp/stage-app/stage.log
                    exit 1
                '''
            }
        }
    }

     post {
             success {
                 script {
                     if (params.RUN_AUTOTESTS) {
                         echo "Запускаем 2-й пайплайн (ветка: ${params.TEST_BRANCH}, API: ${params.api}, UI: ${params.ui})..."
                         build job: 'Pipe-2-Tests',
                               wait: false,
                               parameters: [
                                   string(name: 'TEST_BRANCH', value: params.TEST_BRANCH),
                                   booleanParam(name: 'api', value: params.api),
                                   booleanParam(name: 'ui', value: params.ui)
                               ]
                     } else {
                         echo 'Автотесты пропущены (режим Hotfix). Сразу катим на Прод!'
                         build job: 'Pipe-3-Prod', wait: false
                     }
                 }
             }
         }
     }