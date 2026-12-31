---
title: "Cheap open-source digital wireless audio on stage"
author: Jacob Schooley
excerpt: "I built an IEM system for my band because commercial systems are too expensive."
tags:
  - music
  - hardware
  - embedded devices
  - radio
image:
  path: /assets/images/2026-12-30-iem-system/transmitter-front.jpg
  width: 2920
  height: 2190
---

A few years ago some friends and I got together and [started a band](https://www.instagram.com/tstreet.band), and it's been a blast. I told myself that I refused to be in a band that sounded bad, so I got into sound engineering around the same time and got a good PA system and mixer to run our shows. As it turns out, mixing a show is more complicated than it looks because what musicians hear on stage is different than what the audience is hearing, and if musicians can't hear what they're playing, it becomes pretty difficult to actually play.

Most small bands in our circle use speakers pointed at the singer, keyboardist, and anyone else who doesn't have an amp. There's a big problem with this, though: it's loud! That can be fun, but blasting music as loud as possible as often as small bands play is a great way to slowly lose your hearing. Once that happens, you can never listen to music the same way again.

If you go to a large concert for a popular act, you'll probably notice that each musician has earbuds wired to a pack on their waistband. This is an in-ear monitor system, and it has a ton of benefits over stage wedges. Each musician hears a mix personalized to their taste, so the singer, for example can crank themselves up so they can hear what they're singing over the guitars. I, as a keyboardist, can turn my keys up so I can clearly hear what I'm playing even when it's a pad that's meant to sit in the background. And every performer can set their volume to a comfortable level to protect their hearing.

### Why doesn't every band use IEMs?

Unfortunately, IEM systems tend to be either inconvenient or expensive. Wired IEM systems are relatively affordable, but you have to run an extra wire to every performer, which increases setup time and limits movement for a singer who wants to walk around on stage. Wireless IEM systems solve these problems but tend to be very expensive. Pro acts have the budget for these systems, but small bands often have to resort to wedges and regret it 10 years later when they can't hear high frequencies anymore and have a hard time focusing or sleeping due to tinnitus.

Here's what I mean by expensive. There are a few tiers of these systems:

- [Phenyx](https://phenyxpro.com/collections/in-ear-monitor-system) and [Xvive](https://xvive.com/audio/product/u45d-stereo-in-ear-monitor-wireless-system/), the cheap stuff, \$150-400 per mix. Some small bands use them, but reviews are mixed when it comes to reliability. A 5-person band where everyone wants their own mix would have to spend at least \$750 for the absolute cheapest system.
- Lowest-tier systems from reputable companies ([Sennheiser XSW](https://www.sennheiser.com/en-us/catalog/products/wireless-systems/xsw-iem-set/xsw-iem-set-a-509146) or [Shure PSM300](https://www.shure.com/en-US/products/in-ear-monitoring/psm300)), \$550-900 per mix. These have more reputable companies behind them, but still get mixed reviews from the pros. Minimum \$2750 for my 5-person band.
- A midrange wireless IEM system ([Sennheiser G4](https://www.sennheiser.com/en-us/catalog/products/wireless-systems/ew-iem-g4/ew-iem-g4-a-509609), [Shure PSM900](https://www.shure.com/en-US/products/in-ear-monitoring/psm900)), \$1200-1800 per mix. These are the usual recommendations for a band who wants something that'll be reliable with a large audience. My band would have to spend at least \$6000 for this setup.
- Digital systems that can transmit more than one mix from a single half-rack unit: [Lectrosonics](https://www.sweetwater.com/store/detail/M2TDanteBun1--lectrosonics-m2t-digital-iem-ifb-wireless-transmitter-with-receivers) at \$6306, [Shure Axient](https://www.sweetwater.com/store/detail/ADTDUSG57Bn1--shure-adtd-axient-digital-psm-wireless-dual-system-g57-band-470-608mhz) \$9739 for the 2-channel system, [Sennheiser Spectera](https://www.sweetwater.com/store/detail/SpecBase--sennheiser-spectera-base-station-wireless-transmitter-receiver) \$14000+. If my band had enough money for 5 mixes with one of these systems, we'd be spending it on a van.

_Okay, but I paid $50 for wireless earbuds. What makes these so much more expensive?_ You've probably noticed that Bluetooth wireless earbuds have a delay, usually around a quarter second, from your phone to your ears. When listening to music this isn't a problem. It's noticeable when watching a movie or doomscrolling reels, and it's downright disorienting when playing a video game. The latency is simply too high with Bluetooth earbuds to play an instrument.

This latency comes from the time it takes for your phone to encode the audio and send it over the air and for the earbuds to receive it and decode it. Bluetooth uses the 2.4 GHz wireless band, which happens to be a teeny slot in the RF spectrum that is allowed to be used without a license worldwide, so it's shared by Bluetooth and Wi-Fi and microwaves and so many other devices. If you get a few hundred devices in a crowded area (say, a concert), all those devices have to share the spectrum, and often they step on each other's toes. So a device transfers data and expects the receiver to acknowledge it, and if it doesn't get that confirmation that the receiver got it, it sends it again, and the receiver keeps a buffer to make sure it has enough time to retry getting the data it needs if it missed it the first time. If the buffer is too short, you'll notice it drop out anytime another nearby phone sends data and steps on your phone's signal.

For live performance, the signal has to get from the mixer output to the performer's ears practically instantly (most advertise under 3ms). There's no room for error like there is with Bluetooth. There are a few things they do to make this happen. One is using the UHF spectrum between 470 and 608 MHz (in the US). There are strict restrictions on what is allowed to use these frequencies. Historically this space was reserved for over-the-air TV, but most areas don't have enough TV channels to use it all, so the FCC has decided that wireless audio devices can use it as long as they make sure they aren't interfering with any TV channels in the area. If you run a scan and pick a frequency in this space that isn't being used by TV, you can be pretty sure nothing will interfere with your signal, so all the buffering and waiting for the receiver to confirm isn't necessary.

Physics sometimes gets in the way too. Wireless signals have a tendency to reflect off surfaces and interfere with themselves, or be absorbed by the performer's body, and when this happens, you get small dead spots. Wireless live audio systems, starting with the midrange tiers, use diversity receivers to combat this, which is where the receiver has a second antenna, so if one antenna hits a dead spot, the other one still picks it up. With the fancy digital systems, you can transmit higher quality sound and get better reception, but there's a lot of complicated machinery on the software side. Special audio codecs are used to encode and decode the audio fast enough while still sounding good enough to not trip up the performer, error correction bits are sent along with the audio so the receiver can still decode the correct audio if something does interfere, and all that data has to fit within strict bandwidth limits set by the FCC.

And finally, there's the business aspect. Live audio is a niche market that's difficult to break into, so the companies building and selling these systems are the same companies that started selling microphones in the mid 1900s. Those companies can use their market recognition to set very high margins, knowing that major performers will continue paying for them because they have few options.

I don't want to spend over six grand to get wireless IEMs for my small band that hasn't made that much money in the 2 years we've existed, so I figured, why not try building a kit we can actually afford? As it turns out, that's easier said than done. But it is possible.

### Designing the kit

The goal I set was to build a kit that:

- Could transmit at least 2 stereo channels from one half-rack transmitter
- Reliably enough to use at a gig
- With under 3ms end-to-end latency.

I got pretty close to this goal. I'll discuss more at the end of this post, but I need some help to get all the way there.

We start by understanding that a wireless audio system is a chain by which analog audio gets from an input on one side to a headphone jack on the other. Audio enters the transmitter, is converted into a digital stream, encoded into a smaller stream that fits the bandwidth the radio can handle, combined with another mix, added to an encrypted bitstream with error correction data, and sent to the radio. The receiver picks up the stream, validates and corrects errors in the data if it can (or mutes a section if it can't), decrypts and extracts the audio mix it's configured to listen for, decodes the audio stream, then sends it to the headphone amp.

#### Audio input

I started with the input side from [TeslAux](https://bitzero.tech/posts/2026/10/07/teslaux). I had already built this part, so it was a simple way to get an [I2S](https://www.digikey.com/en/maker/tutorials/2023/what-is-the-i2s-communication-protocol) audio stream. For the performance prototype, I used 2 [HiFiBerry ADC XLR boards](https://www.hifiberry.com/shop/boards/studio-adc/).

#### Processing

I started with a [Raspberry Pi Pico 2](https://www.raspberrypi.com/products/raspberry-pi-pico-2/). As it turns out, this chip is not powerful enough for more than one stereo encode, so I switched to the [Teensy 4.1](https://www.sparkfun.com/teensy-4-1.html), which has the NXP i.MX RT1062 chip. This chip is powerful enough for 4 stereo encodes using the 372kbps ADPCM codec that I spent about 2 weeks' worth of Claude tokens optimizing for the best possible sound in the available bandwidth. The prototype uses a [SOMLabs VisionSOM-RT1170](https://somlabs.com/product/visionsom-rt1170-sls14dual-core-arm-cortex-m7-cortex-m4/), whose RT1176 is effectively a RT1062 with an extra small core to handle control and networking so the main core can be reserved for encoding and radio stuff.

![transmitter-inside.jpg](/assets/images/2026-12-30-iem-system/transmitter-inside.jpg)
_Inside the prototype transmitter_

#### Radio

The radio I chose for the prototype is the Silicon Labs Si4463, specifically this [$3 module from Alibaba](https://www.alibaba.com/product-detail/AS10-M4463D-2km-receiver-wireless-lcd_1600531194467.html?spm=a2756.trade-list-buyer.0.0.4cd976e9iViegO). I used this radio because it's one of the few modules I could find that has an external antenna port, doesn't require soldering castellated pads on a custom carrier board, operates in the 470 MHz range, and has a 1 Mbps direct streaming mode, which is enough for 2 372kbps streams plus error correction and overhead (4 stereo streams would require 2 radios). Its 1 Mbps 4GFSK mode uses around 1.3 MHz bandwidth, which on paper is barely enough to fit the [FCC's 3-channel-per-MHz requirement](https://www.law.cornell.edu/cfr/text/47/15.236).

![prototypes.jpg](/assets/images/2026-12-30-iem-system/prototypes.jpg)
_A few early prototypes, partially stripped for newer builds_

Other radios that might work are the [Silicon Labs EFR32FG23](https://www.silabs.com/wireless/proprietary/efr32fg23-sub-ghz-wireless-soc) and the [Semtech LR2021](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021). The EFR32FG23 supports 2 Mbps modes, which would fit 4 stereo mixes from one radio, and has a sub-50μs FIFO mode. However, there are no easily obtainable modules in the UHF range that I can test with. The LR2021 has been tested up to 2.6 Mbps using undocumented SDR modes but needs more driver work to match the 4463's reliability. None of these radios are sold as a 470-608 MHz module.

On the bodypack side, 2 Si4463 modules are used for full diversity reception. A Teensy 4.1 combines the data from both and corrects errors, taking the first good copy received and muting when signal loss is detected. It then extracts and decodes the audio streams and sends it to the headphone amp. I didn't feel like buying a battery just for this project and soldering in another board for power, so it's powered by a power bank shoved into its 3D-printed enclosure.

<div class="image-row">
  <img src="/assets/images/2026-12-30-iem-system/bodypack-inside.jpg" alt="bodypack inside" />
  <img src="/assets/images/2026-12-30-iem-system/bodypack-wiring.jpg" alt="bodypack wiring" />
</div>

The bodypack is also _huge_ compared to my Audio-Technica bodypack:

![bodypack-size.jpg](/assets/images/2026-12-30-iem-system/bodypack-size.jpg)

What was interesting is how cheap it was to build compared to the commercial systems.

Transmitter (2 stereo mixes), about \$290:

- SoMLabs VisionSOM-RT1170 module: \$77
- SoMLabs VisionCB-RT1176 carrier board: \$49
- 2 HiFiBerry Studio ADC XLR boards: \$140
- Si4463 radio module: \$3
- Raspberry Pi Pico 2 for the front panel: \$5
- Sennheiser EWD Antenna: \$17

Bodypack, about \$84 each:

- Teensy 4.1: \$32
- 2 Si4463 radio modules: \$6
- Adafruit TLV320DAC3100 headphone board: \$7
- 2 Audio-Technica flexible antennas: \$40

That works out to about \$229 per mix, or about \$1290 for my 5-person band (3 transmitters and 5 bodypacks). Per mix, that's in the same range as the cheap stuff, but this is a digital system with diversity receivers, and the commercial systems with diversity start at \$6000 for a band our size. A design with a higher-bandwidth radio, or 2 radios per transmitter, would fit more mixes in each transmitter and bring the price down further.



### Performance and Testing

I spent about two months throwing tokens at firmware for this thing while building multiple prototypes to run it on. This included developing an ADPCM-based codec comparable to other low-latency codecs like AptX and Sennheiser's SeDAC and a bunch of radio testing to figure out the config that would provide the best combination of reliability and low latency.

| Mode                 | Latency | Stereo mix |
|:---------------------|--------:|-----------:|
| `direct`             | 2.22 ms |   384 kb/s |
| `low_latency`        | 2.58 ms |   384 kb/s |
| `standard` (default) | 2.75 ms |   372 kb/s |
| `clear`              | 2.76 ms |   372 kb/s |
| `range`              | 3.11 ms |   324 kb/s |
| `high_quality`       | 2.79 ms |   528 kb/s |
| `max_quality`        | 2.75 ms |   768 kb/s |

These numbers are end-to-end, meaning from the transmitter's audio input to the bodypack's output. I connected the left output of my Scarlett 2i2 directly to its left input. The right output of the Scarlett was run through the IEM system before connecting to its right input, and the test script measured the delay between the inputs.

With this radio, `high_quality` and `max_quality` only have room for one stereo mix. The other five modes carry two.

Each of the modes uses a different bit layout, filter config, and error protection too. The codec splits the audio into four frequency bands (0-6, 6-12, 12-18 and 18-24 kHz), and the four numbers are how many bits each band gets per sample, lowest band first. So 8/6/3/0 spends most of its bits on the low end, where most of the music is, and none above 18 kHz. A and B are the two channels of a stereo mix. Usually A carries what the left and right ears have in common and B carries the difference between them, which needs fewer bits. For hard-panned material it switches to plain left and right. Direct skips the band split and spends 4 bits per sample on each of left and right, which is why it has no filter delay, but has more audible artifacts.

| Mode           | Bits, A             | Bits, B              | Filter delay | Error protection                  |
|:---------------|:--------------------|:---------------------|-------------:|:----------------------------------|
| `direct`       | full band, 4 (left) | full band, 4 (right) |         0 ms | Corrects, all bits                |
| `low_latency`  | 8/4/2/3             | 6/4/2/3              |     0.375 ms | Detects only                      |
| `standard`     | 8/6/3/0             | 6/5/3/0              |      0.54 ms | Corrects, all bits                |
| `clear`        | 8/5/4/0             | 7/4/3/0              |      0.54 ms | Corrects, all bits                |
| `range`        | 7/4/2/3             | 5/3/1/2              |     0.875 ms | Strongest of the five 2-mix modes |
| `high_quality` | 10/8/5/0            | 10/6/5/0             |      0.54 ms | Corrects, all bits                |
| `max_quality`  | 10/9/8/6            | 10/8/8/5             |      0.54 ms | Corrects, all bits                |

As far as range... Let's just say I'm surprised at how far away I can get using $3 radios that aren't designed for this and no antenna matching. The transmitter is using a 1/2 dipole antenna and the bodypack is using 2 of those little flexible antennas that come with standard bodypacks. I was able to transmit from my 2nd-floor lab and receive an audible signal in the basement. It started to drop out as I walked down the basement stairs, but dropouts are muted rather than leaving distracting artifacts in the output.

![transmitter-rear.jpg](/assets/images/2026-12-30-iem-system/transmitter-rear.jpg)
_Rear panel of the prototype transmitter, including inputs for 2 XLR stereo channels_

### I would love some help

I think this thing came together pretty well. I've used it in practice quite a few times and am planning on testing it at an actual gig next week. It sounds so much better than my analog system. The prototype hardware does 2 stereo mixes and keeps latency under 3ms for most formats.

However, I'm at the limit of what I can do with hand-built hardware. Gigging environments are harsh on electronics. Every so often it drops out and I can't tell whether it's caused by firmware bugs or a solder coming loose because of how many times I've dropped the bodypack.

At this point there isn't much more I can do without manufacturing custom hardware. But this is not a hobbyist circuit board. The PCBs required for something like this are much more complicated and expensive to design and build, and when it comes to radio design, I have no idea where to even start with that. Readers, if you work for or know of a company who would be interested in competing in the wireless audio space, I'd love to work with you to make this a reality. The firmware is [open source, AGPL-licensed](https://github.com/jbschooley/OpenStageRF/blob/iem/IEM.md). I don't even care about making money off of something like this. I just want it to exist so my band doesn't go bankrupt trying to protect our hearing.

![transmitter-front.jpg](/assets/images/2026-12-30-iem-system/transmitter-front.jpg)
