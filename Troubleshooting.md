* _**Q : My analysis log throws an error telling that the Review configuration is not valid.**_  
A : Is the SonarQube analysis triggered by a Gerrit review ?  
Most errors in the Review configuration are thrown because the analysis is run with ```mvn sonar:sonar``` and not triggered by Jenkins.  
It can happen if you have multiple jobs under Jenkins which point to the same SonarQube project. Some jobs are triggered by the review, some might be triggered by a cron independently.  
What you can do is to add ```-DGERRIT_ENABLED=false``` as a parameter for jobs that should not run the gerrit trigger plugin.

* _**Q : When using SonarQube 5.1 and running analysis in preview or incremental mode, results are not sent back to Gerrit**_  
A : SonarQube 5.1 dropped the execution of the PostJob part of plugins in preview and incremental mode. It should be restored in 5.2. If you still need to execute the plugin in SonarQube 5.1, you have to run the analysis in normal mode.
**CAUTION** : running in normal mode records every analysis results in SonarQube's database. It might not be what you want.