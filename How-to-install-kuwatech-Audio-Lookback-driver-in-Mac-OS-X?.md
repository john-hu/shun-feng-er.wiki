This doc states the procedure to install [kuwatech Audio Loopback](http://www.kuwatec.co.jp/synvisum/en/man/contents/audiorec.html) driver with step by step.

## Download the driver
We may find the driver at the middle of the website with the following screen:

![The screenshot of dowload link](https://c1.staticflickr.com/1/344/18787785452_b54d03585f_h.jpg)

According to the page, there is only one link for Mac OS installation. But there are two configurations for Mac OS X pre-10.7 and 10.7+. In this doc, we may use 10.7+ to demo the installation.

## Unzip the file
The downloaded file is a zipped file. We may double tap it to unzip it. Once unzipped, there is a pkg file.

![Unzip the file](https://c1.staticflickr.com/1/504/18172136793_36c61f7157.jpg)

## Install it
We can install it just double-tap it. Please note we may need to type password during the installation procedure:

![Install screenshot](https://c1.staticflickr.com/1/555/18792800875_789a02762e_b.jpg)

![Install screenshot 2](https://c1.staticflickr.com/1/327/18605001128_213d71e0b0_b.jpg)

## Check it
Once installed, we can find the kuwatech Audio Loopback driver at Sound of System Preference:

![Sound page of System Preference](https://c1.staticflickr.com/1/337/18170423754_c910b557dc_b.jpg)

## Configure multiple output device (optional)
If we want the audio is played at local and captured by Shun-Feng-Er at the same time, we should create a multiple output device.

### Open Audio MIDI Setup app
We can find Audio MIDI Setup app at Utilities folder:
![utilities folder](https://c1.staticflickr.com/1/465/18170600924_f3d28c6ae4_b.jpg)

The screenshot of Audio MIDI Setup looks like the following:
![audio midi setup screenshot](https://c1.staticflickr.com/1/355/18605428448_0094a4f42e_b.jpg)

We should find the kuwatech Audio Loopback item here, too. If we cannot find it, there should be something wrong at previous installation.

### Create multiple output device
We can tap the `+` (plus) icon at left bottom corner and tap `Create Multi-Output Device` menu item to create it:

![option menu of plus icon](https://c1.staticflickr.com/1/350/18607047059_55f27ec483.jpg)

### Configure it
We need to enable `Built-in Output` device because we want audio to be output to speaker and Shun-Feng-Er. After the configuration, we may have the screenshot like this:

![multiple output device configuration](https://c1.staticflickr.com/1/524/18607047039_81a58b2ef6_b.jpg)

### Use multiple output device
We can go back to Sound of System Preference to use multiple output device after the configuration:

![use multiple output device](https://c1.staticflickr.com/1/528/18605722718_b8ac297572_b.jpg)

### Note for multiple output device
Since we don't understand the `Drift Correction`, we cannot tell you the exact reason of the configuration. We just follow the suggestion from kuwatec.

The drawback of multiple output device is that we cannot volume up/down with the keyboard. The only way to change it is to open Audio MIDI Setup app.
