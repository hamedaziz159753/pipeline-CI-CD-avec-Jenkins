// on va écrire le code du jenkinsfile pour définir le pipeline CI/CD klk
pipeline {
agent {
label 'java'
}
stages {
stage('Verification') {
steps {
sh 'java -version'
sh 'mvn -version'
sh 'git --version'
}
}
}
}
// Test du déclenchement automatique par webhook GitHub hector

