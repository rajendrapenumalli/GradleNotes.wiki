#### Project
* Project is one of the most important concept for Gradle.
* In fact, a project is a representation of what needs to be built and leads to an artifact at the end of the build
  * Projects are registered in the _**settings.gradle**_ file
  * Most of the time, a projet has a _**build.gradle**_ file

#### Task
* A task is a representation of actions that need to be executed during the build process.
* Tasks are two types:
  * default 
  * custom
*  Tasks are defined in the project build script and can have dependencies with each other.

#### Build Phases
* Confiuration
* Initialization
* Execution
#### Confiuration
* Gradle has a feature called configuration on demand
* Gives it the ability to configure only the relevant and necessary projects during the build process
* This is very useful in large Multi-project builds because it could considerably decrease build time.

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
2. applying a plugin using the plugins DSL (plugins {...}) does not work for your private plugins or company plugins which are not published to the official Gradle plugin repo
3. The apply approach is the older, yet more flexible method of adding a plugin to your build.
4. As functionality progresses, the plugins configuration method will overtake the older approach, but at this point both can be and are used concurrently. 

***
### **ext {} block**
#### Sample ext block
```
ext {
    jacksonVersion = '2.8.+'
    log4jVersion = '2.5'
    jstlVersion = '1.2'
    httpVersion = '4.5.+'
    awsVersion = '1.10.+'
    activeMQVersion = '5.14.+'
    commonsVersion = '11.0.3'
}

ext['lombok.version'] = '1.18.2'
ext['spring.version'] = '5.1.3.RELEASE'
ext['flyway.version'] = '5.2.4'
```
https://docs.gradle.org/current/dsl/org.gradle.api.plugins.ExtraPropertiesExtension.html

### Git Hub Repos and Sample Repos
* https://github.com/rajendrapenumalli/mastering-gradle