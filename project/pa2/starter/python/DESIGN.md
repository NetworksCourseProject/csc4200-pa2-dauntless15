# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

The Segment codec is in the file src/etpt.py
The transport is in the file src/transport.py

What each calls:
etpt_recv.py -> transport.py -> transport_etpt.py -> etpt.py
etpt_send.py -> transport.py -> transport_etpt.py -> etpt.py

The loop that waits for a datagram or timer is in transport_etpt.py

The receiver keeps the state rcv_next while the sender keeps the state base.

## 2. Segments and the checksum

§6.1 check locations
1. src/etpt.py lines 119-120
2. src/etpt.py lines 124-125
3. src/etpt.py lines 128-146
4. src/transport_etpt.py lines 386-388


The trasport layer determines the flag, sequence num, acknowledgment num, and payload. It then passses those fields to the ETP codec, which serialze the segment and calculate its checksum. 
I checked its structure, then checksum, and by the specification. 
Before trusting, I tested it using valid, corrupted, and malformed segments. I verified that the valid segments could be decoded and the corrupted or invalid stuff was rejected.

## 3. The sender: window, timer, Go-Back-N

On a timeout, the transmission gets retried until it either goes through without a timeout, or until it reaches the max number of retransmissions, and discards the transmission.
Old, repeated, or corrupted ACKs get ignored and the transport moves on from them.
The etpt_send.py file sets a global window module. a connection to that window is built, and from there, it is open. It slides whenever new ACKs gets transmitted through.


## 4. The retransmission timeout

SRTT is measured as one round trip sample
RTTVAR is measured as half of one round trip sample
RTO is measured by calculating min(max(SRTT + K · RTTVAR, MIN_RTO), MAX_RTO)
Segments give RTT if they did not get retransmitted. If they did get retransmitted, they do not give a sample because the ACK cannot say which transmission it sampled.
After a timeout, RTO gets a backed-off value until the retransmission can replace that value.

## 5. The receiver

The reciever delivers the next item in the order and adds 1 to it's rcv_next state. If it recieves a duplicate, the code will add 1 to a duplicate ACK counter and return. If it recieves an out of order item, it will discard it, but still add 1 to an out of order counter. It adds these so it shows a cumulative ACK and not just the ones that got properly recieved


## 6. Opening and closing

To open a new connection, the connector sends a SYN until it gets acknowledged. It gets a response from an acceptor with the ACK.
A FIN is sent from the connector to the acceptor and it waits there until everything has been transmitted. It waits for more ACKs so it doesn't miss them, and then it closes and the FIN gets returned back to the connector. If something goes wrong and a FIN, SYN, or last ACK gets lost, the transmission will retry until it hits his max retransmission number, and it gets returned.

The weakness of starting every connection at segment 0 is that it makes it easily predictable, and anyone trying to breach the security of your transmission can accomplish that much easier.

## 7. Toward the project

_In the project your PA1 ETP/1 client and server run over this transport. What
already works in both directions, and what you would still have to change? Name
one thing your PA1 code assumed about TCP that ETP-T does differently._

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._

When I ran the make check all my tests were failing, and I was really confused, so I went about debugging. I used the test results to debug and look through the code. There I found out that there was a wrong sequence num advancement. The reciever was treating the sequence numbers as byte-based offsets, but it was supposed to be segment based. I found this our by comparing acknowledgment numbers from the testing with what i was supposed to be seeing. I fixed it by changing the sequence number logic.