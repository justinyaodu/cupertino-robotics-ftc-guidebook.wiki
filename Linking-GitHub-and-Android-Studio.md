_A guide to using GitHub with Android Studio._

## Cloning Repositories
If you are just contributing to the repository and not creating it, ask the person that is the owner of the repository to add you to it on GitHub. 
Select the repository you want to contribute to:

![GitHub Home](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-1.png)

***

Then click on the “Clone or download” button, and copy the link given:

![GitHub: Clone or download](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-2.png)

***

Now open Android Studio. Click on “Check out project from Version Control” and select Git from the drop down menu:

![Android Studio Start](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-3.png)

***

Then, when the window pops up, paste the URL link you copied from the repository into this box:

![Android Studio: Clone repository](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-4.png)

***

Click "Clone" and wait for it to complete downloading the repository. After it is done downloading, another window should pop up, just click "OK" without changing any settings. A new window should pop up. Wait for all the modules and files to load. This might take a while.

You are now setup with Git and Android Studio.

## Sharing Projects onto GitHub

These are the steps to follow if you want to create a repository.

Open the project in android studio and go to File > Settings > Version Control > Git:

![Android Studio: Default settings](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-5.png)

![Android Studio: Git](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-6.png)

***

Click on the "Test" button to test "path to Git executables". If a successful message is shown, everything is OK, if not navigate to the right path for git.exe from where you installed Git and test again.

Then, go to File > Settings > Version Control > GitHub. Enter the email and password used to create your GitHub account and click on the "OK" button:

![Android Studio: GitHub account](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-7.png)

***

Go to VCS > Import into Version Control > Share Project on GitHub. Enter the repository name and description, and click "Share":

![Android Studio: Share](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-8.png)

![Android Studio: Share](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/software/linking-android-studio-and-github/Linking-9.png)

***

Now the project will be uploaded to the GitHub repository. When uploading is finished, you will get a message in Android Studio saying "Successfully shared project on GitHub". Click on the link provided in that message to go to GitHub repository.