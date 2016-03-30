Recipe for a VPN over SSH
=========================

Recent OpenSSH versions already allow the creationg of VPNs using tap devices through its <tt>-w</tt> option. However, it interesting to see how vpnbox's modular approach lends itself to being usable with other transport programs/utilities.

Suppose we have two machines called <tt>righthere</tt> and <tt>overthere</tt>. Both machines are supposed to have a non-privledged user called <tt>vpn</tt>. We also assume righthere's vpn user can log on to overthere over SSH, either using passwords, public keys, or any other method supported by your SSH apps. Moreover, the <tt>unbundle</tt> and <tt>tapio</tt> programs are assumed to have been previously compiled and installed on both machines, accessible in their search PATHs.

Initial setup
-------------

On <tt>righthere</tt>, do as <tt>root</tt>:

<blockquote>
<tt>ip tuntap add tap0 mode tap user vpn group vpn</tt><br/>
<tt>ip link set tap0 up</tt><br/>
<tt>ip addr add 192.168.33.1/30 dev tap0</tt><br/>
</blockquote>

Do the same at `overthere`, changing the IP address to 192.168.33.2 in the last line above.

Starting the VPN
----------------

On <tt>righthere</tt>, run this as the <tt>vpn</tt> user:

<blockquote>
<tt>mkdir /tmp/vpnfifo</tt><br/>
<tt>unbundle tapio tap0 &lt; vpnfifo | ssh vpn@overthere "unbundle tapio tap0" &gt; vpnfifo</tt><br/>
</blockquote>
