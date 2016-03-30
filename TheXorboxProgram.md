The xorbox program
=====================


Receives data from the standard input, encrypts or decrypts the data unsing an hopelessly insecure approach, and sends it to the standard output. Used for cryptanalysis tests and demonstrations only; it is not meant to be used in real secure production enviroments.

Interface
---------

<blockquote>
<tt>xorbox <i>options</i> <i>program</i></tt>
</blockquote>

This program forks twice with the parent handling decryption, the child <tt>exec</tt>ing the program and the grandchild handling encryption. The standard inputs and outputs are chained as if you'd done this in the shell:

<blockquote>
<tt>unxorbox | program | xorbox</tt>
</blockquote>

The <tt>program</tt> is usually [[tapio|TheTapioProgram]]. <tt>xorbox</tt> tries to set the pipe to packet-mode (which requires Linux 3.4 or higher).
  
The encryption function is a simple bytewise XOR operation with the key material, which is not secure at all: it is very easy to recover the key from the encrypted data. There are no integrity checks, no anti-replay, never mind perfect forward secrecy. This program is actually meant as a demonstration of insecure encryption and elementary cryptanalysis techniques.

For a secure encryption utility, use [[secretbox|TheSecretboxProgram]].

Limitations
-----------

Packets coming from or to the tap device or the standard input/output must be at most 4,096 bytes in length. Any more than that will be truncated.  
  
The program will only accept keys up to 32 bytes and must be hexadecimal. 
  
Options
-------

   * <tt>-K <i>file</i></tt>: Specify a file containing one or more encryption keys. 
   * <tt>-k <i>hex</i></tt>: Specify the key to be used for encryption.

See also
--------

   * A minimal VPN with tapio and ucspi.
   * A compressing VPN with tapio, compressbox and ucspi.
   * A secure VPN with tapio, secretbox and ucspi.

