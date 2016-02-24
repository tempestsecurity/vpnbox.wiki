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

Options
-------

   * <tt>-i secs</tt>: generate keepalive packets (20 zero bytes) every this many seconds. 
   * <tt>-k num</tt>: exits if it does not receive num consecutive keepalive packets. Useful when running under transports that do not have explicit termination such as UDP.
   * <tt>-v</tt>: verbose.

Limitations
-----------

   * Packets must be at least 20 bytes and at most 4,096 bytes long. Smaller packets are ignored and larger packets are truncated.
   * `tapio` neither adds nor expects any framing whatsoever -- the packets are copied verbatim to and from the tap interface. It expects to be able to read a full packet in a single `read(3)` operation. So, in order to use it with other `vpnbox` utilities such as `secretbox`, you will need packet-style pipes which are only available on Linux 3.4 or above. Using `tapio` directly with a packet-level transport provider such as `udplisten`, `udpsvd` or `inetd` in UDP mode is fine because it talks directly with the socket.

Notes
-----

   * `tapio` does not use dynamic memory allcation, nor allocates any new memory on the stack after entering its main loop. Also, it does not open any new file descriptors after opening the tap interface.

See also
--------

   * A minimal VPN with tapio and ucspi-*
   * A compressing VPN with tapio, compressbox and ucspi-*
   * A secure VPN with tapio, secretbox and ucspi-*
