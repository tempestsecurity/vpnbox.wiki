The tapio program
=================

Copies data from tun/tap interface to the standard input/output, a basic building block for creating VPNs (virtual private networks).

Interface
---------

<blockquote>
<tt>tapio <i>options</i> <i>device</i></tt>
</blockquote>

This program opens a previously created tun/tap device and loops forever copying the standard input to the tap device and whatever comes from the device to the standard output.

If the device it not specified, it tries <tt>tap0</tt>, <tt>tap1</tt>,... up to <tt>tap999</tt>.

If it receives a <tt>SIGPIPE</tt>, it also sends a <tt>SIGPIPE</tt> to its parent and exits.

Limitations
-----------

Packets coming from or to the tap device or the standard input/output must be at most 4,096 bytes in length. Any more than that will be truncated.

Packets must be at least 20 bytes long.

Options
-------

   * <tt>-i secs</tt>: generate keepalive packets (20 zero bytes) every this many seconds. 
   * <tt>-k num</tt>: exits if it does not receive num consecutive keepalive packets. Useful when running under transports that do not have explicit termination such as UDP.
   * <tt>-v</tt>: verbose.

See also
--------

   * A minimal VPN with tapio and ucspi-*
   * A compressing VPN with tapio, compressbox and ucspi-*
   * A secure VPN with tapio, secretbox and ucspi-*
