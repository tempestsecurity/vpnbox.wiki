The CompressBox program
=================

Receives data from the standard input, compresses or decompresses the data, and sends it to the standard output. Used to enhance transfer speed in VPNs (virtual private networks).

Interface
---------

<blockquote>
<tt>compressbox <i>program</i></tt>
</blockquote>

This program forks twice with the parent handling decompression, the child handling the program and the grandchild handling compression. The standard inputs and outputs are chained as if you'd done this in the shell:

<blockquote>
<tt>uncompressbox | command | compressbox</tt>
</blockquote>
 
The <tt>program</tt> is usually [[tapio|TheTapioProgram]]; using secrebox as the <tt>program</tt> works in the sense that data flows just fine, but hurts performance because compressbox won't be able to compress encrypted data.
  
It uses the [minilzo](http://www.oberhumer.com/opensource/lzo/) library for compression.  

Limitations
-----------

Packets coming from or to the tap device or the standard input/output must be at most 4,096 bytes in length. Any more than that will be truncated.  
  
Packets must be at least 20 bytes long  
  
<tt>compressbox</tt> sets the pipe to packet-mode, which only works on Linux 3.4 or higher.

See also
--------

   * A minimal VPN with tapio and ucspi.
   * A compressing VPN with tapio, compressbox and ucspi.
   * A secure VPN with tapio, secretbox and ucspi.

