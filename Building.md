# How to install vpnbox

## System Requirements

vpnbox requires Linux 3.4 or higher. You will need a C compiler and the make utility. On Debian, you can get everything you need by doing as <tt>root</tt>:

    apt-get install build-essential

## Installation

The recipe below downloads and compiles the programs:

    wget -O vpnbox.zip https://github.com/tempestsecurity/vpnbox/archive/master.zip
    mkdir vpnbox
    cd vpnbox
    unzip -d. ../vpnbox.zip
    make

To install, do as root:

    mv *box tapio unbundle /usr/bin

# Additional Requisites

You will need a [UCSPI](https://cr.yp.to/proto/ucspi.txt)-compliant transport utility.

For UDP-based VPNs, we recommend:

 * https://github.com/tempestsecurity/tsi-ucspi-udp

For TCP-based VPNs, you can use [DJB](https://en.wikipedia.org/wiki/Daniel_J._Bernstein)'s original ucspi-tcp as well:

 * https://cr.yp.to/ucspi-tcp.html

If you want a larger, complex and possibly much buggier encryption system, you can also use one of the several ucspi-ssl implementations around, such as:

 * http://www.fehcom.de/ipnet/ucspi-ssl.html

We don't recommend that, though. We recommend you stick with the provided [[secretbox|TheSecretboxProgram]] encryption utility.