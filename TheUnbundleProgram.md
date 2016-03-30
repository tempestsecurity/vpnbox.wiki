The unbundle program
====================

Unbundles a stream into packets and vice-versa.

Interface
---------

<blockquote>
<tt>unbundle <i>options</i> <i>program</i></tt>
</blockquote>

This program forks twice with the parent handling unbundling, the child <tt>exec</tt>ing the program and the grandchild handling bundling. The standard inputs and outputs are chained as if you'd done this in the shell:

<blockquote>
<tt>unbundle | program | bundle</tt>
</blockquote>

The <tt>program</tt> is usually [[secretbox|TheSecretboxProgram]] or [[compressbox|TheCompressboxProgram]]. <tt>unbundle</tt> tries to set the output pipe to packet-mode (which requires Linux 3.4 or higher).

When unbundling, <tt>unbundle</tt> reads a two-byte length header from standard input, truncates that to a 12-bit number, then reads that many bytes (so it reads at most 4,096 bytes). It then sends the data just read to the standard output in a single write operation.

When bundling, it reads a packet from the standard input, then writes two bytes with the length of the just read packet, followed by the packet itself, in a single write operation to the standard output.

<tt>unbundle</tt> is often used in conjunction with the other *box programs ([[secretbox|TheSecretboxProgram]], [[xorbox|TheXorboxProram]], [[compressbox|TheCompressboxProgram]]) when using them with stream-like transports such as TCP. It also works with packet-oriented transports such as UDP, but it is redundant, providing no benefit at all.

Limitations
-----------

Packets must must be at most 4,096 bytes in length. Any more than that will be truncated.  
  
Options
-------

None.

Diagnostics
-----------

   * "might not fit": it is receiving packets faster than the intermediary buffer used for splitting packets can hold.

See also
--------

   * A minimal VPN with tapio and ucspi.
   * A compressing VPN with tapio, compressbox and ucspi.
   * A secure VPN with tapio, secretbox and ucspi.
