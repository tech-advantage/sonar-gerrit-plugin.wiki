* v2.2.2   
This release is a major improvement of the plugin.
It includes major changes :   
you can choose what value is voted for bad, neutral and good review   
you can choose to automatically create a new branch in SQ when analyzing a branch in Gerrit   
you can use SSH to interact with Gerrit (Gerrit v2.11+ only)   
Requires SQ 4.5.6+ LTS (but can be rebuilt against any 4.5+)

* v2.2.1   
This version seamlessly disables the plugin when not called from Gerrit.  
It allows to run SQ analysis on-the-fly from all tools.  
Requires SQ 4.5.1+ LTS

* v2.2.0  
This version is a rework of the plugin to use injection.  
Internal components extend BatchComponent and are injected were needed, isolating and simplifying concerns.  
Requires SQ 4.5.1+ LTS

* v2.1.0  
This version adds anonymous login feature.  
Requirements are the same than 2.0.0

* v2.0.0  
This version is the first made by TECH'advantage and include new features such custom label vote, custom comment message, threshold …  
Requires SQ 4.3.2 to work but can be compiled for SQ 4.0+