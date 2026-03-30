@Library('jenkins-shared-library')_ 

def configMap = [
    project : "roboshop",
    component : "cart"
]

if( !env.BRANCH_NAME.equalsIgnoreCase('main')){
    nodejsEKSPipeline.call(configMap)
}
else {
    echo "Proceed with PROD process"
}
