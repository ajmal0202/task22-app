
pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'ajmal002/task22-app'
        GITOPS_REPO = 'https://github.com/ajmal0202/task22-gitops.git'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$IMAGE_NAME:build-$BUILD_NUMBER" .'
            }
        }

        stage('Tag Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }

                sh 'docker tag "$IMAGE_NAME:build-$BUILD_NUMBER" "$IMAGE_NAME:$IMAGE_TAG"'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE_NAME:$IMAGE_TAG"

                        docker logout
                    '''
                }
            }
        }

        stage('Update GitOps Repository') {
            steps {
                withCredentials([gitUsernamePassword(
                    credentialsId: 'github-gitops-credentials',
                    gitToolName: 'Default'
                )]) {
                    sh '''
                        set -eu

                        TEMP_DIR=$(mktemp -d)
                        trap 'rm -rf "$TEMP_DIR"' EXIT

                        git -c credential.helper= clone --branch main "$GITOPS_REPO" "$TEMP_DIR/gitops"

                        cd "$TEMP_DIR/gitops"

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        sed -i "s|image: $IMAGE_NAME:.*|image: $IMAGE_NAME:$IMAGE_TAG|" deployment.yaml

                        grep -Fq "image: $IMAGE_NAME:$IMAGE_TAG" deployment.yaml

                        git diff -- deployment.yaml

                        if git diff --quiet -- deployment.yaml; then
                            echo "Image tag is already up to date."
                        else
                            git add deployment.yaml

                            git commit -m "Update application image to $IMAGE_TAG"

                            git -c credential.helper= push origin main
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Successfully published ${IMAGE_NAME}:${IMAGE_TAG}"
            echo "GitOps repository updated successfully."
            echo "Argo CD will synchronize the deployment."
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

