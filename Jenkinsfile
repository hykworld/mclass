pipeline {
    agent any // 어떤 에이전트(실행 서버)에서든 실행 가능

    tools {
        maven 'maven 3.9.12' // Jenkins Tools에 등록한 이름과 정확히 일치해야 함
    }

    environment {
        // // 배포에 필요한 변수 설정
        // DOCKER_IMAGE = ""
        // CONTAINER_NAME = ""
        // JAR_FILE_NAME = ""
        // PORT = ""

        // REMOTE_USER = ""
        // REMOTE_HOST = ""
        // REMOTE_DIR = ""
        // SSH_CREDENTIALS_ID = "9a00e65d-e137-48f1-b937-188e0819100c"
    }

    stages {
        stage('Git Checkout'){
            steps {
                // Jenkins가 연결된 Git 저장소에서 최신 코드 체크아웃
                checkout scm
            }
        }
    }
}