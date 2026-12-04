# PA2 — ETP-T: a Reliable Transport over UDP

**Team:** _each member's full name, GitHub username and course (CSC 4200 or 5200), one per line; a student working alone lists one
Vidhula Oviya Vasanthan, dauntless15, csc 4200
Madeline Griffin, maddiecg, CSC 4200
_
**Language:** _Python_
**Our profile:** _30 ___ ms, bottleneck _2000_ kbit/s — the repository owner's (from `etpt_relay.py --show-profile OWNER`)_
**Submitted commit:** _74282373d4fdc84f411755ce0d0d34d4734b9055_

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile OWNER                        # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

_Replace this with anything else a grader needs: dependencies you installed, the
Python or gcc version you used, how to run your own tests._

## What works and what does not

_Be specific and honest. Paste the `Execution: N / 30 points` and `Build and
repository: N / 10` lines from `make check`. 


Sender tests (your etpt-send; a scripted receiver)
  S01  PASS   2 pt  64 KiB through the relay; stats line; ACKs the receiver's FIN
  S02  PASS   2 pt  256 KiB with 5% loss each way
  S03  PASS   2 pt  reordering, jitter and duplicates
  S04  PASS   2 pt  5% corruption each way: corrupted ACKs ignored
  S05  PASS   2 pt  window: reaches exactly W outstanding, never more (W = 4, 32)
  S06  PASS   2 pt  Go-Back-N timeout: resends all outstanding; RTO from samples; backoff
  S07  PASS   1 pt  every segment sent has a valid header and checksum
  S08  PASS   1 pt  empty file
  S09  PASS   1 pt  no receiver: 9 SYNs, then exit 2
  S10  PASS   2 pt  600 ms round trip: RTO adapts (RFC 6298, Karn)
  S11  PASS   1 pt  srtt_ms and rto_ms reflect the real round trip

Receiver tests (your etpt-recv; a scripted stop-and-wait sender)
  R01  PASS   2 pt  64 KiB through the relay; stats line; sends its own FIN
  R02  PASS   2 pt  5% loss and 5% duplicates each way
  R03  PASS   2 pt  10% corruption: every corrupted segment counted, none delivered
  R04  PASS   2 pt  out-of-order and repeated segments: cumulative ACKs
  R05  PASS   1 pt  repeated SYN acknowledged
  R06  PASS   1 pt  FIN retransmitted until ACKed; repeated FIN re-ACKed in linger
  R07  PASS   1 pt  malformed datagrams counted and ignored
  E01  PASS   1 pt  your sender to your receiver: 2% loss, reordering, 4 Mbit/s

Repository (scored by the same rules at grading)
  build 3/3  (assumed: --no-build)
  required files 1/2  missing: evidence/pa2-capture.pcap
  commit history 3/3  (15 commits on 6 day(s))
  transport seam 2/2
  Build and repository: 9 / 10

Evidence and documents
  - measurements.csv: measured with uncommitted changes (allowed, but commit first next time)
  - measurements.csv: full sweep for dauntless15 (72 runs), all intact
  - missing evidence/pa2-capture.pcap
  - ANALYSIS.md: etpt-facts still empty: profile_delay_ms, profile_rate_kbps, d_trans_ms, sw_predicted_kbps, w_fill_segments, sw_measured_kbps, plateau_kbps, plateau_window

Execution: 30 / 30 points

List any test that fails and what
you believe the cause is. 

Most arent failing now, but when I was working through it there were a lot of silly things that I missed that I had to go debuging to fgure out.

Known limitations go here, not in a footnote. An
honest "S10 fails because ..." earns more than silence._

I don't think there was a lot of limitations.

## Who did what

_One short paragraph or table per member: what each of you designed, wrote, tested
and measured. Commit under your own name, so the history agrees with this. Every
member must still be able to explain every part._

Oviya: I designed and wrote the etpt.py and transport_etpt.py for sending, receiving, timers and connection closing. I also tinkered with the makefile path and the AI-USE and the README. I also ran the make check. I also added the measurments and throughput.

Madeline: I reran measurements to corroborate data. I completed the Evidence, and did the analysis data, calculations, and questions. I also completed the design file and answered most of the questions related to the design.

## Files

| File | What it is |
|---|---|
| `src/...` | |
| `DESIGN.md` | design document |
| `AI_USE.md` | AI-use disclosure and log |
| `evidence/pa2-capture.pcap` | loopback capture of one transfer through the relay |
| `evidence/measurements.csv` | the full measurement sweep for our profile |
| `evidence/throughput.svg` | the plot the sweep produced |
| `evidence/ANALYSIS.md` | our analysis |

---

## Authorship statement

Each of us who signs below is an author of this submission. Except where this
README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every
part of it — code, documents and evidence — and each of us can explain any line of
it to the instructor or GTA. Each of us is responsible for its correctness,
including any part a generative AI tool helped us produce. Our use of AI tools is
disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come
from our own programs, run by us. _Every member signs on a line of their own;
add a line for each member._

**Signed:** _full name_  **Date:** _date_
**Signed:** _Vidhula Oviya Vasanthan_  **Date:** _12/4/26_
**Signed:** _Madeline Griffin_  **Date:** _12/4/26_