pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/Users/apple/TKC/Software's/apache-maven-3.9.11/bin:${env.PATH}"
        TOMCAT_HOME = "/Users/apple/TKC/Software's/apache-tomcat-10.1.47"
    }

    stages {

        // ===== FRONTEND BUILD =====
        stage('Build Frontend') {
            steps {
                dir('F-API') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        // ===== FRONTEND DEPLOY =====
        stage('Deploy Frontend to Tomcat') {
            steps {
                sh '''
                FRONTEND_PATH="$TOMCAT_HOME/webapps"

                echo " Deploying frontend to: $FRONTEND_PATH"

                # Remove old frontend
                rm -rf "$FRONTEND_PATH/rmapi"

                # Create new folder and copy built files
                mkdir -p "$FRONTEND_PATH/rmapi"
                cp -R F-API/dist/* "$FRONTEND_PATH/rmapi"

                echo "Frontend deployed successfully!"
                '''
            }
        }

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                dir('S-MAPI') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        // ===== BACKEND DEPLOY =====
        stage('Deploy Backend to Tomcat') {
            steps {
                sh '''
                WEBAPPS_PATH="$TOMCAT_HOME/webapps"

                echo " Deploying backend WAR to: $WEBAPPS_PATH"

                # Remove old WAR and exploded folder
                rm -f "$WEBAPPS_PATH/springbootmapi.war"
                rm -rf "$WEBAPPS_PATH/springbootmapi"

                # Copy new WAR
                cp S-MAPI/target/*.war "$WEBAPPS_PATH/springbootmapi.war"

                echo " Backend deployed successfully!"
                '''
            }
        }
    }

    post {
        success {
            echo ' Deployment Successful!'
        }
        failure {
            echo ' Pipeline Failed.'
        }
    }
}
