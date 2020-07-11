**Video Recording:**

Notes from Natalie subsystem checkout:
* as best practice, run `sudo apt-get update` and `sudo apt-get upgrade` as first step
* to install vlc `sudo apt get-install vlc` is an invalid operation. I used `sudo apt install -y vlc` and it successfully installed vlc
* make note to `git status` and if not already on devel branch, `git checkout devel` so users build your modified code
* to install cmake (before ./buildme): `sudo apt-get install cmake`

good troubleshooting tips:
* as a check run`raspivid -t -0` and video from your PiCam should show, verifying connection
