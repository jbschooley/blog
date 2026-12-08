---
title: "Cheap open-source digital wireless audio on stage"
author: Jacob Schooley
excerpt: "I built an IEM system for my band because commercial systems are too expensive."
tags:
  - music
  - hardware
  - embedded devices
  - radio
#image:
#  path: /assets/images/2026-10-07-teslaux/teslaux.jpg
#  width: 2245
#  height: 771
---

A few years ago some friends and I got together and [started a band](https://www.instagram.com/tstreet.band), and it's been a blast. I told myself that I refused to be in a band that sounded bad, so I got into sound engineering around the same time and got a good PA system and mixer to run our shows. As it turns out, mixing a show is more complicated than it looks because what musicians hear on stage is different than what the audience is hearing, and if musicians can't hear what they're playing, it becomes pretty difficult to actually play.

Most small bands in our circle use speakers pointed at the singer, keyboardist, and anyone else who doesn't have an amp. There's a big problem with this, though: it's loud! That can be fun, but blasting music as loud as possible as often as small bands play is a great way to slowly lose your hearing. Once that happens, you can never listen to music the same way again.

If you go to a large concert for a popular act, you'll probably notice that each musician has earbuds wired to a pack on their waistband. This is an in-ear monitor system, and it has a ton of benefits over stage wedges. Each musician hears a mix personalized to their taste, so the singer, for example can crank themselves up so they can hear what they're singing over the guitars. I, as a keyboardist, can turn my keys up so I can clearly hear what I'm playing even when it's a pad that's meant to sit in the background. And every performer can set their volume to a comfortable level to protect their hearing.

### Why doesn't every band use IEMs?

Unfortunately, IEM systems they tend to be either inconvenient or expensive. Wired IEM systems are relatively affordable, but you have to run an extra wire to every performer, which increases setup time and limits movement for a singer who wants to walk around on stage. Wireless IEM systems solve these problems but tend to be very expensive. Pro acts have the budget for these systems, but small bands often have to resort to wedges and regret it 10 years later when they can't hear high frequencies anymore and have a hard time focusing or sleeping due to tinnitus.

Here's what I mean by expensive. There are a few tiers of these systems:

- [Phenyx](https://phenyxpro.com/collections/in-ear-monitor-system) and [Xvive](https://xvive.com/audio/product/u45d-stereo-in-ear-monitor-wireless-system/), the cheap stuff, \$150-400 per mix. Some small bands use them, but reviews are mixed when it comes to reliability. A 5-person band where everyone wants their own mix would have to spend at least \$750 for the absolute cheapest system.
- Lowest-tier systems from reputable companies ([Sennheiser XSW](https://www.sennheiser.com/en-us/catalog/products/wireless-systems/xsw-iem-set/xsw-iem-set-a-509146) or [Shure PSM300](https://www.shure.com/en-US/products/in-ear-monitoring/psm300)), \$550-900 per mix. These have more reputable companies behind them, but still get mixed reviews from the pros. Minimum \$2750 for my 5-person band.
- A midrange wireless IEM system ([Sennheiser G4](https://www.sennheiser.com/en-us/catalog/products/wireless-systems/ew-iem-g4/ew-iem-g4-a-509609), [Shure PSM900](https://www.shure.com/en-US/products/in-ear-monitoring/psm900)), \$1200-1800 per mix. These are the usual recommendations for a band who wants something that'll be reliable with a large audience. My band would have to spend at least \$6000 for this setup.
- Digital systems that can transmit more than one mix from a single half-rack unit: [Lectrosonics](https://www.sweetwater.com/store/detail/M2TDanteBun1--lectrosonics-m2t-digital-iem-ifb-wireless-transmitter-with-receivers) at \$6306, [Shure Axient](https://www.sweetwater.com/store/detail/ADTDUSG57Bn1--shure-adtd-axient-digital-psm-wireless-dual-system-g57-band-470-608mhz) \$9739 for the 2-channel system, [Sennheiser Spectera](https://www.sweetwater.com/store/detail/SpecBase--sennheiser-spectera-base-station-wireless-transmitter-receiver) \$14000+. If my band had enough money for 5 mixes with one of these systems, we'd be spending it on a van.

_Okay, but I paid $50 for wireless earbuds. What makes these so much more expensive?_ You've probably noticed that Bluetooth wireless earbuds have a delay, usually around a quarter second, from your phone to your ears. When listing to music this isn't a problem. It's noticeable when watching a movie or doomscrolling reels, and it's downright disorienting when playing a video game. The latency is simply too high with Bluetooth earbuds to play an instrument.

This latency comes from the time it takes for your phone to encode the audio and send it over the air and for the earbuds to receive it and decode it. Bluetooth uses the 2.4 GHz wireless band, which happens to be a teeny slot in the RF spectrum that is allowed to be used without a license worldwide, so it's shared by Bluetooth and Wi-Fi and microwaves and so many other devices. If you get a few hundred devices in a crowded area (say, a concert), all those devices have to share the spectrum, and often they step on each other's toes. So a device transfers data and expects the receiver to acknowledge it, and if it doesn't get that confirmation that the receiver got it, it sends it again, and the receiver keeps a buffer to make sure it has enough time to retry getting the data it needs if it missed it the first time. If the buffer is too short, you'll notice it drop out anytime another nearby phone sends data and steps on your phone's signal.

For live performance, the signal has to get from the mixer output to the performer's ears practically instantly (most advertise under 3ms). There's no room for error like there is with Bluetooth. There are a few things they do to make this happen. One is using the UHF spectrum between 470 and 608 MHz (in the US). There are strict restrictions on what is allowed to use these freqencies. Historically this space was reserved for over-the-air TV, but most areas don't have enough TV channels to use it all, so the FCC has decided that wireless audio devices can use it as long as they make sure they aren't interfering with any TV channels in the area. If you run a scan and pick a frequency in this space that isn't being used by TV, you can be pretty sure nothing will interfere with your signal, so all the buffering and waiting for the receiver to confirm isn't necessary.

Physics sometimes gets in the way too. Wireless signals have a tendency to reflect off surfaces and interfere with themselves, or be absorbed by the performer's body, and when this happens, you get small dead spots. Wireless live audio systems, starting with the midrange tiers, use diversity receivers to combat this, which is where the receiver has a second antenna, so if one antenna hits a dead spot, the other one still picks it up. With the fancy digital systems, you can transmit higher quality sound and get better reception, but there's a lot of complicated machinery on the software side. Special audio codecs are used to encode and decode the audio fast enough while still sounding good enough to not trip up the performer, error correction bits are sent along with the audio so the receiver can still decode the correct audio if something does interfere, and all that data has to fit within strict bandwidth limits set by the FCC.

And finally, there's the business aspect. Live audio is a niche market that's difficult to break into, so the companies building and selling these systems are the same companies that started selling microphones in the mid 1900s. Those companies can use their market recognition to set very high margins, knowing that major performers will continue paying for them because they have few options.

I don't want to spend over six grand to get wireless IEMs for my small band that hasn't made that much in the 2 years we've existed, so I figured, why not try building a kit we can actually afford? As it turns out, that's easier said than done. But it is possible.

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

The radio I chose for the prototype is the Silicon Labs Si4463, specifically this [$3 module from Alibaba](https://www.alibaba.com/product-detail/AS10-M4463D-2km-receiver-wireless-lcd_1600531194467.html?spm=a2756.trade-list-buyer.0.0.4cd976e9iViegO). I used this radio because it's one of the few modules I could find that has an external antenna port, doesn't require soldering castellated pads on a custom carrier board, operates in the 470 MHz range, and has a 1 Mbps direct streaming mode, which is enough for 2 372kbps streams plus error correction and overhead (4 stereo streams would require 2 radios). Its 1 Mbps 4GFSK mode uses around 1.3 MHz bandwidth, which on paper is barely enough to fit the [FCC's 3-channel-per-MHz requirement](https://www.law.cornell.edu/cfr/text/47/15.236).

Other radios that might work are the [Silicon Labs EFR32FG23](https://www.silabs.com/wireless/proprietary/efr32fg23-sub-ghz-wireless-soc) and the [Semtech LR2021](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021). The EFR32FG23 supports 2 Mbps modes, which would fit 4 stereo mixes from one radio, and has a sub-50μs FIFO mode. However, there are no easily obtainable modules in the UHF range that I can test with. The LR2021 has been tested up to 2.6 Mbps using undocumented SDR modes but needs more driver work to match the 4463's reliability. None of these radios are sold as a 470-608 MHz module.

On the bodypack side, 2 Si4463 modules are used for full diversity reception. A Teensy 4.1 combines the data from both and corrects errors, taking the first good copy received and muting when signal loss is detected. It then extracts and decodes of the audio streams and sends it to the headphone amp.

### Performance and Testing

