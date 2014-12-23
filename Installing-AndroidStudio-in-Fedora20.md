#Download
##Download Android Studio and SDK tools
    http://developer.android.com/sdk/index.html

    android-studio-ide-135.1641136-linux.zip

#JDK1.7
    $ sudo yum install java-1.7.0-openjdk java-1.8.0-openjdk-devel

#Set JAVA_HOME
    $ vi ~/.bashrc  
    add line:  
    export JAVA_HOME=/usr/lib/jvm/java-1.7.0/`
      
    $ source ~/.bashrc

#Exec.
    $ unzip ./android-studio-ide-135.1641136-linux.zip  
    $ cd android-studio/bin/  
    $ ./studio.sh

