Today, as HOMER is not available on Uppmax, I started the day installing HOMER on my laptop.

To do so I used the installation guide that can be found at http://homer.ucsd.edu/homer/introduction/install.html

My laptop has a bash/windows subsystem for linux (Ubuntu 16.04) running in parallel with windows 10 and so I installed HOMER on the following directory: /mnt/c/homer, first by downloading the configureHomer.pl script to this location and then running the following commands:

    perl ./configureHomer.pl -install

[the command above installs HOMER on the current (.) folder]

    sudo -H pip install deeptools

[the command above installs deeptools for later use]

    perl configureHomer.pl -list

[the command above presents a list of the available modules in HOMER]

    perl configureHomer.pl -install human-o

    perl configureHomer.pl -install human-p


