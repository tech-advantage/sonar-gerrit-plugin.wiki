* _**Q : My analysis log throws an error telling that the Review configuration is not valid.**_  
A : Is the SonarQube analysis triggered by a Gerrit review ?  
Most errors in the Review configuration are thrown because the analysis is run with ```mvn sonar:sonar``` and not triggered by Jenkins.  
It can happen if you have multiple jobs under Jenkins which point to the same SonarQube project. Some jobs are triggered by the review, some might be triggered by a cron independently.  
What you can do is to add ```-DGERRIT_ENABLED=false``` as a parameter for jobs that should not run the gerrit trigger plugin.