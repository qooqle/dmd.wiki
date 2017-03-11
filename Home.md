Welcome to the dmd wiki!

# Project Scope
This software is "Data Model Driver" which provides Yang conversion from standard Yang model (e.g., OpenConfig) to vendor Yang mode (e.g., Cisco IOS-XR data models) on OpenDayLight platform.

# Development
## Initial Maven options
`mvn archetype:generate -DarchetypeGroupId=org.opendaylight.controller -DarchetypeArtifactId=opendaylight-startup-archetype -DarchetypeRepository=http://nexus.opendaylight.org/content/repositories/opendaylight.release/ -DarchetypeCatalog=http://nexus.opendaylight.org/content/repositories/opendaylight.release/archetype-catalog.xml -DarchetypeVersion=1.2.2-Boron-SR2`

## Answer the questions
```
Define value for property 'groupId': : org.opendaylight.dmd
Define value for property 'artifactId': : dmd
Define value for property 'package':  org.opendaylight.dmd: : 
Define value for property 'classPrefix':  ${artifactId.substring(0,1).toUpperCase()}${artifactId.substring(1)}
Define value for property 'copyright': : WIDE Project 
```
