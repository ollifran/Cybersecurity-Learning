# IPv6

## IPv6 was introduced to solve the address space limitation of IPv4.

While IPv4 has 32 bits, IPv6 has 128 bits.

Address allocation depends on the prefix.

#### Global Unicast

Prefix: 2 or 3

#### Link-Local Unicast

Prefix: FE80::/64

#### Unique Local Unicast — IPv4 private equivalent

Prefix: FD::/8

#### Multicast Addresses

Prefix: FF

There are network nodes that can operate in `IPv4-only` or `IPv6-only mode`.

In this case, they can only communicate with their respective networks.

We can use protocols to enable communication between IPv6-only nodes and IPv4 networks, and vice versa.

Protocols: ISATAP, 6to4, Teredo, PortProxy
