# How to install vpnbox

## System Requirements

vpnbox requires Linux 3.4 or higher. You will need a C compiler and the make utility. On Debian, you can get everything you need by doing as <tt>root</tt>:

    apt-get install build-essential

## Installation

Download the vpnbox package then do this as any unprivileged user:

    mkdir vpnbox
    cd vpnbox
    unzip -d. ../vpnbox-0.1.zip
    make
    

