Before starting, I want to note that this is only for enhanced controllers.

# Installing
1. Copy AutoKick.jar to drive F:. It can be anywhere on drive F: but I usually make it F:\AutoKick\AutoKick.jar but others will save it as F:\AutoKick.jar. Remember drive F: is case sensitive; it needs to be AutoKick.jar, not AUTOKICK.JAR. In my instructions, I'm going to assume you saved it as F:\AutoKick\AutoKick.jar.
1. Update the Java 6 Controller Classpath in System Configuration by adding: _(Remember this is case sensitive and those are slashes (/) not backslashes (\\). This is part of the Linux system.)_
  * /cdrive/f_drive/adxetc/java/lib/os4690.zip
  * /cdrive/f_drive/AutoKick/AutoKick.jar

***

1. Add the AutoKick background task
  1. Controller Configuration-> Background Applications->Define a background application
  * Initial Message: AutoKick
  * Program Name: javaebin:java.386
  * Parameter List: AutoKick
  * Start when master: Y
  * Stop when not master: N
  * Start when not master: Y
  * Stop when master: N

***
Then activate System Configuration and Controller Configuration then reboot