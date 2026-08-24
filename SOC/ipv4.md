# IPv4

## Variable Length Subnet Masking > VLSM

### Class A

255     .0       .0       .0       
11111111.00000000.00000000.00000000


### Class B
255     .255     .0       .0
11111111.11111111.00000000.00000000


### Class C
255     .255     .255     .0   
11111111.11111111.11111111.00000000

To determine the octet form of the IP:

Using this sequel:
128 64 32 16 8 4 2 1 = the total sum of all these numbers is 255

### Each time we use a number from the sequence above, we "turn it on" using 1, or leave it as 0 if the number is not used.

IP example 192.168.0.0

Let's sum

192 = 128 + 64

We used here the first two numbers of the sequel so we need to turn these numbers ON.
128 64 32 16 8 4 2 1
  1  1  0  0 0 0 0 0

For the first octet 192 > 11000000

Second octet 168:
Let's do the same thing again

128 64 32 16 8 4 2 1
  1  0  1  0 1 0 0 0

128 + 32 + 8 = 168

For the second octet 168 > 10101000

So we have until now

192     .168     .0       .0
11000000.10101000.00000000.00000000


For the subnet mask
255.    .255     .255     .0
11111111.11111111.11111111.00000000

1 AND 1 = 1
1 AND 0 = 0
0 AND 1 = 0
0 AND 0 = 0

If both bits are 1, the result is 1. Otherwise, the result is 0.

Example:

IP:          192      .168      .0        .0
             11000000 .10101000 .00000000 .00000000

Subnet Mask: 255      .255      .255      .0
             11111111 .11111111 .11111111 .00000000

Result:      192      .168      .0        .0
             11000000 .10101000 .00000000 .00000000









