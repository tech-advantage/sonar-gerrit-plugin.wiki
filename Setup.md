Installation
------------

There is a build package available here: [sonar-gerrit-plugin-2.0-rc1.jar](https://github.com/tech-advantage/sonar-gerrit-plugin/releases/download/2.0-rc1/sonar-gerrit-plugin-2.0-rc1.jar).
Or you can build it for yourself. Clone this repository, package it and put a package to your sonar plugins directory.

```bash
mvn clean package
cp target/sonar-gerrit-plugin-2.0.jar $SONAR_DIR/extensions/plugins
$SONAR_DIR/bin/your-architecture-here/sonar.sh restart
```

Configure Jenkins
-----------------

This plugin is intended to use with Gerrit Trigger plugin: https://wiki.jenkins-ci.org/display/JENKINS/Gerrit+Trigger on a Jenkins server.
Then you should set up Sonar plugin in Jenkins.  
Log in as admin, Manage Jenkins - Configure System - Sonar - Advanced… - Additional properties: add and adjust your settings:
```
-DGERRIT_SCHEME=http -DGERRIT_HTTP_PORT=8080 -DGERRIT_HTTP_USERNAME=sonar -DGERRIT_HTTP_PASSWORD=sonar_password
```

Last step is to add Post-Build action - SonarQube™ to every Jenkin's job you want to.

Configure Gerrit
----------------

You need to be able to connect to Gerrit with a valid username and password through HTTP or HTTPS. User can be part of the Non-Interactive Users group.
Plugin vote on Code-Review label. To vote on another label, add a new label on Gerrit and change the plugin settings

```
[label "Quality-Check"]
    function = MaxWithBlock
    value = -1 Issues to be corrected
    value =  0 No score
    value = +1 Code is clean
```