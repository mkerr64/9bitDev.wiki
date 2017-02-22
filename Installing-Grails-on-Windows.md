# How to install Grails on Windows

These are the steps I followed to get Grails running on my Windows 8 computer. Hopefully they should work for everyone.
If you have any questions, just send a message on the slack.

## Steps

1. Download JDK and Grails
2. Add and modify system environment variables
3. Set up IntelliJ
4. Set up Grails
5. Check that Grails is working

Part 3 and onward you can find in the
[first tutorial slideshow](https://ethamajin.github.io/CS2212B-2017/resources/TUTORIAL%201%20-%20GRAILS.pptx) on Grails and REST.

*Estimated time: 2-5 hours, but most of this is spent downloading or installing files*

### 1. Download JDK and Grails

Download the JDK available [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
And make sure to install the latest Windows x64 JDK (currently 1.8u121).  
Click [here](https://grails.org/download.html) to get Grails, then extract it to a folder of your choice.

### 2. Add and modify environment variables

> Open control panel > System > Advanced system settings > Advanced tab > Environment variables

Create new **system variables** (not user variables) and we're gonna call them `GRAILS_PATH` and `JAVA_PATH`.
These are so that you can easily edit them later if need be.

Set `GRAILS_PATH = (path of your Grails extraction)`

Set `JAVA_PATH = (path of your JDK installation)` (for me it's `C:\Program Files\Java\jdk1.8.0_121`)

Next, we're gonna add to the **system variable** `Path` (not user variable - there's one in both sections).
Just check to see if there's a semicolon at the end first, because there should be one.

Now that you've found the variable `Path`, add `%GRAILS_PATH%\bin;%JAVA_PATH\bin;` at the end of its value.

### 3. Set up IntelliJ

Go [here](https://www.jetbrains.com/student/) and apply for the student package.
Then click on the links in their emails in order to download and install IntelliJ IDEA Ultimate.

Installation notes:
- Don't skip anything
- Get the live edit tool (in the Featured plugins step)
- Complete initial setup

At this point, IntelliJ's start window should now be showing. Click on
> Configure > Project Defaults > Project Structure

When the settings show up, click on
> Project SDK > New > JDK > JDK location

- The JDK location is the same as the one we put in earlier for `JAVA_PATH`

Once you're done, we'll come back to it.

### 4. Set up Grails

This part I took directly from the [slideshow](https://ethamajin.github.io/CS2212B-2017/resources/TUTORIAL%201%20-%20GRAILS.pptx) Ethan made on Grails.

First, create a folder called GrailsTutorial. Then open command prompt at this
folder (you can Shift + right click > Open command window here) and type the following:

    grails create-app TaskList

Wait a minute while it sets up the project

    chdir TaskList
    grails

Wait ~10 minutes while it downloads dependencies

    run-app

After a minute, it'll be up and running! You can try checking it out at localhost:8080.
Next we'll stop it and create some domain classes.

    stop-app
    create-domain-class Task
    create-domain-class TaskList
    exit

Now to see what it looks like in IntelliJ.

### 5. Check that Grails is working

> Switch to IntelliJ > click on Open > select the TaskList folder (under GrailsTutorial)

Set everything the way Ethan has it in his picture [in slide 20](https://ibb.co/gg7jqa).

- I only had to change the gradle wrapper radio button

The sidebar should be on `Project`. In the hierarchy, open
> TaskList > grails-app > domain > tasklist

to find the `Task` and `TaskList` we made earlier. Right click either one of these, and if you see `Grails` and `New > Grails Domain Class` then you've successfully installed Grails! From here you can follow Ethan's slideshow from slide 23
to get an idea of how to use it.

