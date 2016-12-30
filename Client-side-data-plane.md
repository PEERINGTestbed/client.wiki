# Default routing table

The default BIRD configuration installs best routes to table `151`
(check with `ip route show table 151`, but beware that full routing
tables are very large).

# Default IP address and routing

The client scripts add the `.1` IP in any announced prefix to the
loopback interface.  This is so the machine replies to any pings
or traceroutes probes that it receives.

The client scripts also install source-routing rules to route all
packets with source IP address in one of the prefixes in `prefixes.txt`
using table `151` (i.e., through the OpenVPN tunnel).

# Disabling RP filtering

If a packet arrives on an interface, e.g., `tap1`, and the reply would
go out of a different interface, e.g., `tap2`, then Linux would
filter the reply and not send it.  Note that this is likely to happen
in a PEERING client.  For example, if you receive a ping from
destination `D1` on `tap1` but the route in table `151` for `D1`
would send the packet out of `tap2` (because that is the route
BIRD preferred toward `D1`), then the reply would get filtered.
This is called Reverse Path filter.  Read more about it [here][1].
You can disable the RP filter running something like:
``` {bash}
for i in /proc/sys/net/ipv4/conf/*/rp_filter ; do
  echo 2 > $i 
done
``` 

 [1]: http://tldp.org/HOWTO/Adv-Routing-HOWTO/lartc.kernel.rpf.html