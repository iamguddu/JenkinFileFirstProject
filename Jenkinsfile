pipeline {
    agent any

    stages {
        stage('Build JAR') {
            steps {
                // Run Maven build
                bat 'mvn clean install'
            }
        }

        stage('Run Spring Boot App') {
            steps {
                // Run the packaged JAR
                bat 'java -jar target\\JenkinFileFirstProject-1.0-SNAPSHOT.jar'
            }
        }
    }
}
