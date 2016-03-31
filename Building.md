# How to install vpnbox

## System Requirements

vpnbox requires Linux 3.4 or higher. You will need a C compiler and the make utility. On Debian, you can get everything you need by doing as <tt>root</tt>:

    apt-get install build-essential

## Installation

The recipe below downloads and compiles the programs:

    wget -O vpnbox.zip https://github.com/tempestsecurity/vpnbox/archive/master.zip
    mkdir vpnbox
    cd vpnbox
    unzip -d. ../vpnboz.zip
    make

To install, do as root:

    mv *box tapio unbundle /usr/bin

# Additional Requisites

You will need at least one of the UCSPI transport utilities as well. For UDP-based VPNs, we recommend:

 * https://github.com/tempestsecurity/tsi-ucspi-udp

