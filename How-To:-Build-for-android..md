## 7 Step Process

1. To start download the android sdk <https://developer.android.com/studio/index.html#downloads> ( you only need the command line tools ), and the android ndk <https://developer.android.com/ndk/downloads/index.html>.

2. Extract the files from android-sdk_r[XXX]-linux.tgz and android-ndk-r[XXX]-linux-x86_64.zip.

3. Run android-sdk-linux/tools/android and install build tools for 24.0.1 and android-16.

4. Create links to the extracted folders: lib-aldaron/src/android-sdk and lib-aldaron/src/android-ndk.

5. Plug in device through USB you want to test on.

6. Open up project you want to port in terminal and type:
    ```
    make android --silent
    ```
    or
    ```
    make android-with-ads --silent
    ```

7. You will be prompted for keystore stuff, fill it out ( you only have to once ).  You will also be prompted for keystore password which you'll have to type in every time, but after that the rest is automatic and your program will be running on your phone!  Yay!