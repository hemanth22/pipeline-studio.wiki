```python
# set_env_vars.py
import json

def parse_deploy_json_and_get_env_vars(json_file_path):
    with open(json_file_path, 'r') as f:
        data = json.load(f)

    ipaddress = data['ipaddress']
    username = data['username']
    hostname = data['hostname']

    env_var_name = f'{ipaddress}-{username}-{hostname}'.replace('.', '_')
    env_var_value = f'{ipaddress}-{username}-{hostname}'

    # Print in a key=value format for Jenkins to capture
    print(f'{env_var_name}={env_var_value}')

if __name__ == "__main__":
    import sys
    parse_deploy_json_and_get_env_vars(sys.argv[1])

```


```
pipeline {
    agent any

    environment {
        SOURCE_BRANCH_NAME = "${params.SOURCE_BRANCH_NAME}"
        RELEASE_BRANCH_NAME = "${params.RELEASE_BRANCH_NAME}"
        GITHUB_SOURCE_URL = "${params.GITHUB_SOURCE_URL}"
        ANSIBLE_PLAYBOOK = 'deploy.playbook'
        SUDO_PASSWORD = 'hemanth'
        DEPLOY_ENV_VAR = ''
    }

    stages {
        stage("Initialization of Jenkins") {
            steps {
                sh '''
                echo "Initial step"
                ls
                ls $WORKSPACE/
                '''
                echo "${GITHUB_SOURCE_URL}"
                echo "${RELEASE_BRANCH_NAME}"
            }
        }
        
        stage('Checkout SCM') {
            steps {
                script {
                    echo "Checking out the source code"
                    def scmConfig = [$class: 'GitSCM',
                        branches: [[name: "${RELEASE_BRANCH_NAME}"]],
                        doGenerateSubmoduleConfigurations: false,
                        userRemoteConfigs: [[
                            url: ""+GITHUB_SOURCE_URL+"",
                            credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e'
                        ]]
                    ]
                    def scmData = checkout(scmConfig)

                    GIT_COMMIT_DATE = sh(returnStdout: true, script: 'git log -1 --format=%cd --date=iso').trim()

                    echo "scmData.GIT_BRANCH=${scmData.GIT_BRANCH}"
                    echo "scmData.GIT_COMMIT=${scmData.GIT_COMMIT}"
                    echo "scmData.GIT_URL=${scmData.GIT_URL}"
                    commitId = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    version = env.BUILD_NUMBER + '_' + commitId
                    println version
                    checkout([
                      $class: 'GitSCM',
                      branches: [[name: 'main']],
                      extensions: [[$class: 'RelativeTargetDirectory', relativeTargetDir: 'pipeline']],
                      userRemoteConfigs: [[credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e',
                      url: "https://github.com/hemanth22/pipeline-studio.git" ]]
                    ])
                }
            }
        }

        stage('Parse Deploy JSON and Set Env Vars') {
            steps {
                script {
                    // Capture the output from the Python script
                    def result = sh(script: 'python3 $WORKSPACE/set_env_vars.py $WORKSPACE/deploy.json', returnStdout: true).trim()

                    // Parse the result and set it as an environment variable
                    def (envVarName, envVarValue) = result.split('=')
                    env[envVarName] = envVarValue
                    env.DEPLOY_ENV_VAR = envVarName

                    echo "Set environment variable ${envVarName}=${envVarValue}"
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying project. Last commit date: ${GIT_COMMIT_DATE}"
                echo "Deployment Environment Variable: ${env.DEPLOY_ENV_VAR}"

                sh '''
                ls $WORKSPACE/
                echo "================================================="
                ls $WORKSPACE/pipeline/BIT
                echo "================================================="
                cp -v $WORKSPACE/pipeline/BIT/deploy.playbook $WORKSPACE
                echo "================================================="
                ls $WORKSPACE/
                echo "================================================="
                '''
                runAnsiblePlaybook(ANSIBLE_PLAYBOOK, SUDO_PASSWORD)
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Last commit date was: ${GIT_COMMIT_DATE}"

            deleteDir()
        }
    }
}

def runAnsiblePlaybook(playbook, password) {
    sh """
        ansible-playbook -vvvvv ${playbook} -e "ansible_become_pass=${password}"
    """
}
```