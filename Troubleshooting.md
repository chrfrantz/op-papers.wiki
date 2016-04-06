# Copying disk identifier across terminals 

Target terminal: /dev/tty1

    df | grep "/dev/disk" | awk '{print $1;}' > /dev/tty1