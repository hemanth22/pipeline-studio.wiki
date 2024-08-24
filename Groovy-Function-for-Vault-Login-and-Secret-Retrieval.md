```Jenkins.groovy
import groovy.json.JsonSlurper

pipeline {
    agent any

    environment {
        VAULT_ADDR = 'https://your-vault-address:8200'  // Replace with your Vault address
        VAULT_USERNAME = 'your-username'  // Replace with your Vault username
        VAULT_PASSWORD = 'your-password'  // Replace with your Vault password
        OBJECT_ID = 'some-object-id'  // Replace with your actual OBJECT_ID value
    }

    stages {
        stage("Initialization") {
            steps {
                script {
                    // Login to Vault and retrieve secrets using the function
                    def secret = vaultLoginAndRetrieveSecret(env.VAULT_USERNAME, env.VAULT_PASSWORD, env.OBJECT_ID)
                    echo "Retrieved secret: ${secret}"
                }
            }
        }
    }
}

def vaultLoginAndRetrieveSecret(username, password, objectId) {
    // Define the Vault address and login command
    def vaultAddr = env.VAULT_ADDR
    def loginCommand = "vault login -method=userpass username=${username} password=${password}"
    
    // Execute the Vault login command
    sh(script: loginCommand, returnStatus: true) // returnStatus: true allows capture of exit status

    // Define the command to retrieve the secret
    def getSecretCommand = "vault kv get -field=secret_value secret/data/${objectId}"
    
    // Retrieve the secret and capture its value
    def secret = sh(script: getSecretCommand, returnStdout: true).trim()
    
    return secret
}

```