# Installing / Updating

If you are running a Jenkins server and want to update to the latest snapshot version, create a new pipeline with the following definition:

```
pipeline {
    agent any
    stages {
        stage('checkout') {
            steps{
                dir('peass') {
                    git url: 'https://github.com/DaGeRe/peass.git'
                }
                dir('peass-ci') {
                    git branch:'main', url: 'https://github.com/jenkinsci/peass-ci-plugin'
                }
            }
        }
        stage('build'){
            steps{
                dir('peass') {
                    sh 'unset MAVEN_CONFIG && ./mvnw clean install -DskipTests'
                }
                dir('peass-ci') {
                    sh 'unset MAVEN_CONFIG && ./mvnw clean package -DskipTests'
                    sh 'rm $JENKINS_HOME/plugins/peass-ci* -rf'
                    sh 'cp target/peass-ci.hpi $JENKINS_HOME/plugins/'
                }
            }
        }
    }
}
```

Afterwards, restart your jenkins (by visiting `/restart` on your installation).

The pipeline needs to remove the plugin before installing the new version, because Jenkins will otherwise extract the `hpi` file partially. Due to this fact, Peass-CI will only be usable after the restart (also the old plugin version will not work anymore). If you prefer to keep the old version, you could remove the `rm` and the `cp` step from the pipeline, download the built peass-ci.hpi and upload it via the Jenkins web interface.