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