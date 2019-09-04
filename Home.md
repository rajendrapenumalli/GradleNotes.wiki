```
Understanding the difference between  gradle plugins block

apply plugin: 'someplugin1'
apply plugin: 'maven'

and other plugins Clousure:

plugins {
   id 'org.hidetake.ssh' version '1.1.2'
}
```
1. The plugins block is the newer method of applying plugins, and they must be available in the _**Gradle plugin repository**_. 
2. The apply approach is the older, yet more flexible method of adding a plugin to your build.