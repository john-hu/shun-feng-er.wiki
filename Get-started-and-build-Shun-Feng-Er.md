This article introduce how to build entire project of shun-feng-er step by step.

##Clone project from Github
First, get [shun-feng-er](https://github.com/john-hu/shun-feng-er) source code from GitHub. You can use any method you familiar or just type the following commend on your console.

    git clone https://github.com/john-hu/shun-feng-er.git target_dir

Note that the `target_dir` is the directory you want to place shun-feng-er's source code. And although we clone the source code from shun-feng-er's origin repository now. One you want to start contribute your code, we're highly recommend you fork this project to your own account. For more detail to how to contribute, we will post another article to intro that soon.

When you finished download(clone) the project to your local site. You will see their are three folder in the project folder(default folder name is shun-feng-er): Ear, Month and sample-keys.

##Build Server(Ear) project
As we [mentioned](https://github.com/john-hu/shun-feng-er), Shun-Feng-Er is split in to module: Server(Ear) and Client(Month). The Server module is a Java project, run at server, and listen to the client. it's code are contains in *Ear* folder.

We use [IntelliJ IDEA](https://www.jetbrains.com/idea/) as our IDE. Once you installed IntelliJ IDEA and open it first time. you will see this welcome window:

![IntelliJ IDEA welcome](https://googledrive.com/host/0B8IgglTADG9nTXR3VGg1SEZyWnM)

Click **Open** and choose *Ear* folder which in project folder you created before.

![IntelliJ IDEA select Ear project](https://googledrive.com/host/0B8IgglTADG9nejFqRElzOEFRT00)

OK!! Now you successfully open **Ear** Project of Shun-Fen-Er

![IntelliJ IDEA Ear project](https://googledrive.com/host/0B8IgglTADG9nTHdxTXVycGZDWEE)

Next step, we will start run/debug the project in IDE. First, open *Run/Debug Configuration* window.

![IntelliJ_edit_run_configuration](https://googledrive.com/host/0B8IgglTADG9nNVhjR1VhOWRFSVE)

Press the *+* button and choose *Application* to create a new configuration

![IntelliJ_add_run_config](https://googledrive.com/host/0B8IgglTADG9nb2hMamhRcnpqWmc)

Fill the form by the following information:

- Name: *Ear*
- Main Class: *com.miidio.audio.server.Main*
- Program arguments: *--key-path ../sample-keys/server1.jks --key-pass shun-feng-er --password 1234*
- Working directory: *your_target_dir/shun-feng-er/Ear*

![IntelliJ_Ear_run_config](https://googledrive.com/host/0B8IgglTADG9nSFNwYmxBcGFqWFU)

Note that the most important part is the *--key-path* argument should match the path where the *key*'s location. In this example we use the *sample-key* which is already contained in the project folder. We will introduce more detail about this in other article. 

When you finished this form. click *ok* to close the window. And you will see the *Run* button on the right top corner. just like this picture:

![IntelliJ_run_Ear_button](https://googledrive.com/host/0B8IgglTADG9nOVZHTUc3WTRtZEU)

Press the *Run* button and it will start running service. When you see the information at the bottom of the window just like the following picture. it means the server is now successfully listening to the client. You can press the *stop* button on the left side to stop service anytime.

![IntelliJ_Ear_runing](https://googledrive.com/host/0B8IgglTADG9nNDVCS0FzUGx0QW8)

##Build Client(Month) Project
The Client(Month) module is an android project. We use [Android Studio](https://developer.android.com/sdk/index.html) as other IDE. 

Once you have installed Android Studio IDE. You will see the following welcome window:

![Android Studio welcome window](https://googledrive.com/host/0B8IgglTADG9nT2VXOHNVVERGclE)

Press *Open an existing Android Studio project* and choose *Month* folder which in project folder you created before.

![Choose Month folder](https://googledrive.com/host/0B8IgglTADG9ndkFHTTZ5V190Yk0)

Now you successfully open **Month** Project of Shun-Fen-Er.

![Month project in Android Studio](https://googledrive.com/host/0B8IgglTADG9nUkMwUzhqYUQwTnc)

Next step, we are going to run this application. Before we do that. You need to prepare an android phone and plugged in with USB or BT keyboard. Make sure you have already [enable USB debug mode](http://www.kingoapp.com/root-tutorials/how-to-enable-usb-debugging-mode-on-android.htm) and connect it to your computer. 

Press the *Run* button on the top of the window.

![Android Studio run button](https://googledrive.com/host/0B8IgglTADG9ncW9zY3RSaGVGdUU)

Select *Choose a running device* and choose your android device.

![Choose running device](https://googledrive.com/host/0B8IgglTADG9nWF9HTTNYalc2MFk)

Now it starting install shun-feng-er app to your android device. When it finish, you will see the following UI on your phone.

![Shun-Feng-Er app](https://googledrive.com/host/0B8IgglTADG9nSTk1aHdxeklITDA)

*To Be continue.....*
