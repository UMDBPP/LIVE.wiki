**Video Recording:**

Notes from Natalie subsystem checkout:
* as best practice, run `sudo apt-get update` and `sudo apt-get upgrade` as first step
* to install vlc `sudo apt get-install vlc` is an invalid operation. I used `sudo apt install -y vlc` and it successfully installed vlc
* make note to `git status` and if not already on devel branch, `git checkout devel` so users build your modified code
* as stated in the rasperrypi/userland README [here](https://github.com/raspberrypi/userland), you need to install cmake and an ARM cross-compiler before building any code with ./buildme:
* to install cmake: `sudo apt-get install cmake`
* to install ARM cross-compiler follow README in userland repo
