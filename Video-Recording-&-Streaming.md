**Video Recording Setup:**
* To capture the video feed on the Raspberry Pi camera module, we modified to source code of the native raspivid application in order to allow us to simultaneously stream the video feed and save it as segmented clips. 
* For our purposes, the modified version of the raspivid application and all the other dependent applications must be downloaded.
* Preliminary Steps: 
     1. For good practice, run `sudo apt-get update` and `sudo apt-get upgrade` before downloading any other applications.
     2. Download VLC on the Raspberry Pi by typing `sudo apt-get install vlc` in the terminal.
     3. Download github on the Raspberry Pi by typing `sudo apt-get install git` in the terminal.
     4. Once github has finished downloading, clone the UMDBPP/userland repository containing the modified source code of the raspivid 
        application by typing `git clone https://github.com/UMDBPP/userland.git` in the terminal.
     5. When the repository is successfully cloned on the Pi, navigate to the userland directory by typing cd userland in the terminal 
        window.
     6. Run `git status` command in the terminal and verify you are on the devel branch. If you are not, run `git checkout devel` to switch 
        over to the devel branch.
     7. Compile all of the code in the repository by typing `./buildme` in the terminal window.
     8. When all of the code finishes compiling, type raspivid in the terminal window. You can now see that under the list of commands, 
        there is an additional command "-send" which is not native to the default raspivid application that comes pre-installed on the Pi.
     9. To verify that the application works and that the Pi Camera Module is connected properly, run `raspivid -t 0` in the terminal. A 
        window should pop up, displaying video feed from the Pi Camera Module. To exit this window, press Ctrl + C on the keyboard.

**Video Streaming Setup:**
* VLC media player must be installed on the Pi, as it is the application through which the h264 raw video feed will be piped. The VLC media player will turn this video feed into an RTSP stream, which can be viewed via the VLC media player on other devices.
     * If not already downloaded, the VLC media player can be installed on the Pi by typing sudo apt-get install vlc in the terminal 
       window. 
     * The VLC media player should also be downloaded on another computer, from which you would like to also watch the video stream. The 
       application can be downloaded from the internet.

Notes from Natalie subsystem checkout:
* as best practice, run `sudo apt-get update` and `sudo apt-get upgrade` as first step
* to install vlc `sudo apt get-install vlc` is an invalid operation. I used `sudo apt install -y vlc` and it successfully installed vlc
* make note to `git status` and if not already on devel branch, `git checkout devel` so users build your modified code
* to install cmake (before ./buildme): `sudo apt-get install cmake`

good troubleshooting tips:
* as a check run`raspivid -t -0` and video from your PiCam should show, verifying connection
