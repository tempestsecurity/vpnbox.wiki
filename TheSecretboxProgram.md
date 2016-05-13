The secretbox program
=====================


Receives data from the standard input, encrypts or decrypts the data using a highly secure, state-of-the-art encryption system, and sends it to the standard output.

Interface
---------

<blockquote>
<tt>secretbox <i>options</i> <i>program</i></tt>
</blockquote>

This program forks twice with the parent handling decryption, the child <tt>exec</tt>ing the program and the grandchild handling encryption. The standard inputs and outputs are chained as if you'd done this in the shell:

<blockquote>
<tt>unsecretbox | program | secretbox</tt>
</blockquote>

The <tt>program</tt> is usually [[tapio|TheTapioProgram]] or [[compressbox|TheCompressboxProgram]]. <tt>secretbox</tt> tries to set the pipe to packet-mode (which requires Linux 3.4 or higher). It also requires packetized input; if you use with a stream-like transport such as TCP or SCTP in streaming mode, use it in conjunction with the [[unbundle|TheUnbundleProgram]] utility.

When encrypting, <tt>secretbox</tt> reads packets from the standard input and outputs them in encrypted form in the standard output, prepending a 24-byte nonce and a 16-byte authenticatior, resulting in a 40-byte overhead; take that into account when setting MTUs when using <tt>secretbox</tt> along with packet-oriented transports such as UDP (this issue is moot on stream-oriented transports such as TCP). The initial nonce is chosen randomly and incremented on every packet.

When decrypting, <tt>secretbox</tt> reads packets from the standard input and uses the first eight bytes of the nonce as a 64-bit sequence number for the anti-replay detector. If the packet is deemed a replay, it is ignored. Otherwise, it's authenticator is checked, so forgeries are also ignored. The packet's sequential number is then marked as valid and the decrypted packet is written to the standard output.

Options
-------

   * <tt>-K <i>file</i></tt>: Specify a file containing one or more encryption keys in hex. 
   * <tt>-k <i>hex</i></tt>: Specify the key to be used for encryption.
   * <tt>-w num</tt>: Set the anti-replay window to num, 256 packets by default.

Diagnostics
-----------

<tt>secretbox</tt> maintains two counters: the number of packets ignored as duplicates and the number of packets ignored as forgeries. After incrementing either one, it writes to the standard error an informational line with the current value of the counters, limited to one line each 10 seconds.

Security
--------

Of course, for communication to occur, both endpoints must use the exact same key -- if you get the bad packet counter incrementing for every packet you send, it means you're using different keys. The keys must be chosen via a random (hard to reproduce and/or predict) process and your adversaries must not get to know or guess it.

The cryptographic primitive used is xsalsa20poly1035 from [libsodium](https://download.libsodium.org/doc/). The [nonce](https://en.wikipedia.org/wiki/Cryptographic_nonce) is long enough that the chance of duplicates is negligible, assuming your system's random number generator is good.

The anti-replay algorithm is described in [RFC 6479](https://tools.ietf.org/html/rfc6479).

If you want to demonstrate the dangers of insecure encryption and elementary cryptanalysis techniques, use [[xorbox|TheXorboxProgram]].

Limitations
-----------

Packets must must be at most 4,096 bytes in length. Any more than that will be truncated.  
  
The program will only accept keys up to 32 bytes.

The anti-replay algorithm holds only a certain number of out-of-order packets, specified with <tt>-w</tt> (256 by default). Late packets older than that window will be ignored. The idea is that the window should be large enough that this should be negligibly rare.

The current version of <tt>secretbox</tt> does not provide [perfect forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy). Future versions will.

The anti-replay algorithm will incorrectly consider one single packet in every 2^64 packets as a duplicate. This is considered negligible.

The security of the system depends crucially on your system's random number generator being unpredictable to adversaries, never twice generating the same sequence and that they must be uniformly distributed. Note that most operating system's random number generator use interrupt timings as source of input, which may be surprisingly deterministic and/or reproducible in certain kinds of hardware, particularly in idle or recently rebooted systems. Also be aware that the "snapshot" and "resume" features of virtual machines and hypervisors typically also emcompass the entropy pools and may make the random number generators repeat themselves.
  
Options
-------

   * <tt>-K <i>file</i></tt>: Specify a file containing one or more encryption keys in hex. Must be owner-readable only (i.e., it file mode should be 0400)
   * <tt>-k <i>hex</i></tt>: Specify the key to be used for encryption.
   * <tt>-w num</tt>: Set the anti-replay window to num, 256 packets by default.

See also
--------

   * [[A minimal VPN with tapio and ucspi|MinimalVpnWithTapio]].
   * [[A compressing VPN with tapio, compressbox and ucspi|CompressingVpnWithTapio]].
   * [[A secure VPN with tapio, secretbox and ucspi|SecureVpnWithTapio]].
   * [[A secure, compressing VPN with tapio, compressbox, secretbox and ucspi|SecureCompressingVpnWithTapio]]
