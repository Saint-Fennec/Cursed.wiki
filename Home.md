# Envrionment Setup
## Download Java
A Java Development Kit (JDK) for Java 17 (recommended) or newer. Temurin Adoptium JDKs are easily available and recommended. You can download them here: https://adoptium.net/releases.html
## Setup JAVA_HOME
1. Open the Terminal application
2. Enter the command /usr/libexec/java_home -V to list the current options for java_home
3. Open the file ~/.bash_profile in a text editor
4. Add the line export JAVA_HOME=$(/usr/libexec/java_home)
5. Save and close the file
6. Open the Terminal and run the command source ~/.bash_profile to apply the changes
7. Check the value of the JAVA_HOME variable with the command echo $JAVA_HOME 
## Install Java IDE
Any Java IDE, like [IntelliJ IDEA](https://www.jetbrains.com/idea/)