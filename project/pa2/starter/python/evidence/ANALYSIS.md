# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

_Paste the output of `python3 ~/csc4200-course/project/pa2/etpt_relay.py
--show-profile OWNER` (the repository owner's username), the commit `make measure` recorded, and anything
unusual about your runs._

Output of etpt_relay.py:
relay 1.1 (2026-11-09): 127.0.0.1:7000 -> 127.0.0.1:7001  delay 30 ms, rate 2000 kbit/s, queue 100, loss 0.0, jitter 0.0 ms, reorder 0.0, dup 0.0, corrupt 0.0, seed 3319399431
^C{
 "relay": "1.1 (2026-11-09)",
 "params": {
  "delay_ms": 30,
  "rate_kbps": 2000,
  "queue": 100,
  "loss": 0.0,
  "jitter_ms": 0.0,
  "reorder": 0.0,
  "dup": 0.0,
  "corrupt": 0.0,
  "seed": 3319399431
 },
 "forward": {
  "received": 20,
  "forwarded": 20,
  "dropped_loss": 0,
  "dropped_queue": 0,
  "duplicated": 0,
  "corrupted": 0,
  "reordered": 0,
  "bytes": 16712
 },
 "reverse": {
  "received": 20,
  "forwarded": 20,
  "dropped_loss": 0,
  "dropped_queue": 0,
  "duplicated": 0,
  "corrupted": 0,
  "reordered": 0,
  "bytes": 320
 },
 "max_outstanding": 4,
 "sender_segments": 19,
 "syns": 1,
 "fins": {
  "fwd": 1,
  "rev": 1
 },
 "malformed": {
  "fwd_checksum": 0,
  "fwd_header": 0,
  "rev_checksum": 0,
  "rev_header": 0
 }
}

the commit that 'make measure' made was called "captured measurments"


## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms:   30                                  # one-way delay d from your profile, ms

profile_rate_kbps:  2000                                # bottleneck rate R from your profile, kbit/s

d_trans_ms:         (1040 * 8 bits)/2000 = 4.16 ms      # transmission delay of one full segment, L/R, ms
sw_predicted_kbps:  (1024 * 8 bits)/ (60 + 4.16) = 127.68 kbit/s    # predicted stop-and-wait goodput, kbit/s
w_fill_segments:    (60 + 4.16)/4.16 = 15.42 segments   # window that just fills the link, segments
sw_measured_kbps:   63.5 kbit/s                         # median goodput at W = 1, loss 0, from your CSV
plateau_kbps:       1860.8 kbit/s                       # highest median goodput at loss 0, from your CSV
plateau_window:     W = 32                              # the W at which it occurred (on a tie, the smaller W)
```

## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_



## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_

The loss curve rougly doubles in goodput as the window doubles until around W = 16. goodput at W = 32 gets a little larger than W = 16, and W = 64 is roughly even with W = 32. W = 128 then dramitically drops to about 1/3 of W = 64's goodput. w_fill_segments measured at 15.42 segments, which falls in like with our observations from the curve. The plateau was 1860.8 kbps/s, and the bottleneck was 1969, making the plateau 94.5% of the capacity. It can't be used to it's full capacity due to processing delays, or additional information, like headers.

## Q3. Stop-and-wait

_Compare sw_measured_kbps with sw_predicted_kbps. Account for the difference:
what does the formula leave out that your real system does?_

The measured median value was 63.5, but the predicted was 127.68. The measured value was around half of what the formula predicted. This could be because either the roundtrip time or the transmission delay, or both, were larger than what the formula accounted for. This could be due to timeouts, processing time, or other delays that happen that the formula does not take into account. 

## Q4. Loss, Go-Back-N and the queue

_How do 1% and 5% loss change goodput at small and large windows? Why does
Go-Back-N suffer more at large windows? Look at W = 128: what happened even at
loss 0? Use the fwd_dropped_queue and retransmissions columns, and say what a
sender would need to do to avoid it._

At 1% and 5% loss, the goodput does not get as high and it falls at larger windows faster. Go-Back-N suffers more at large windows because if 1 packet gets lost, it has to retransmit what got lost and all of the subsequent packets. At W = 128, in all cases, the goodput lowered. according to the fwd_dropped_queue, there were only dropped queues on the W = 128, which also had the highest retransmission numbers. Selective repeat could be used to fix this to lower retransmissions and dropped queues.

## Q5. The timer

_Using the srtt_ms and rto_ms columns, explain how your RTO relates to your round
trip at small windows and at W = 64, and why it changed. What does Karn's rule
protect against? What would happen in your profile with a fixed RTO of 20 ms,
and with a fixed RTO of 2 s?_

At W = 64, the rto_ms value more than doubles from the W = 32 value, and the srtt_ms grows with it. This number changes because there is more likely to be more retransmissions in a larger window and it builds up a queue to deal with that, leading to longer timeouts. Klarns rule takes not samples from a retrasmitted segment so it will not increase the time like this. A fixed timeout of 20 ms would be too short, and very few segments would make it through before the timeout. A fixed timeout of 2 s is far longer than is necessary and would take much longer than necessary.