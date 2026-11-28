
pipeline {
    agent any

    stages {

        stage('Checkout GitHub Code') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully'
            }
        }

        stage('Check Java and Maven') {
            steps {
                sh '''
                    if [ -x /opt/homebrew/bin/brew ]; then
                        BREW=/opt/homebrew/bin/brew
                    else
                        BREW=/usr/local/bin/brew
                    fi

                    BREW_PREFIX=$($BREW --prefix)

                    export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"

                    echo "Checking Java..."
                    java -version

                    echo "Checking Maven..."
                    mvn -version

                    echo "Checking Chrome..."
                    ls "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
                '''
            }
        }

        stage('Execute Selenium Tests') {
            steps {
                sh '''
                    if [ -x /opt/homebrew/bin/brew ]; then
                        BREW=/opt/homebrew/bin/brew
                    else
                        BREW=/usr/local/bin/brew
                    fi

                    BREW_PREFIX=$($BREW --prefix)

                    export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"

                    echo "Starting Selenium Login Automation..."

                    mvn clean test
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }

        success {
            echo 'SELENIUM AUTOMATION PASSED!'
        }

        failure {
            echo 'SELENIUM AUTOMATION FAILED!'
        }
    }
}
