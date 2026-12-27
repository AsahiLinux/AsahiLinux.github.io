+++
date = "2026-12-27T19:00:00+10:00"
draft = false
title = "Progress Report: Linux 7.4"
slug = "progress-report-7-4"
author = "James Calligeros"
+++

Happy holidays everyone! Linux 7.4 has finally released, and with it another progress
report.

## More upstreaming
We continued to post patches to the kernel mailing lists this cycle, with some exciting
changes coming down the pipe. Yureka submitted initial DeviceTrees for M5 family devices,
which are enough to boot to penguins in a framebuffer. Michael Reeves has also
submitted CPU operating point information for M3 family SoCs, which is important for
Energy-Aware Scheduling and CPU frequency control.

Work also continues on getting big-ticket items upstream. Discussions around the AVD driver,
macaudio driver, and USB support for M3 devices are ongoing on the mailing list, so stay
tuned!

## Sample rate shenanigans
Apple makes use of multiple models of speaker amplifier chip. Most machines have a variant
of the Texas Instruments TAS2764, however the M1 MacBook Air and 13" M1 MacBook Pro (the
one with the touchbar) use a variant of TI's TAS2770. The headset jack on all machines
use yet another set of chips, this time two different variants of Cirrus Logic's CS42L42.

When we first enabled speaker support on M1 and M2 machines, we had locked down the hardware
sample rate to 48 kHz to mirror macOS's behaviour. While this worked well, it resulted
in a lot of unnecessary resampling when playing back audio at other sample rates. This
resampling adds a small amount of delay to the processing graph, which is something that
we already have enough of. 

To remedy this situation, we recently enabled playback support for sample rates up to
96 kHz on the speakers, and up to 192 kHz on the headset jack. This worked perfectly
for most of our supported machines and reduced CPU use in most situations while
also improving audio quality and latency! We were very happy with the outcome, until
we started receiving reports of speakersafetyd crashes on the M1 MacBook Air and M1
MacBook Pro...

There did not seem to be any rhyme or reason to these crashes, other than each one
having the same failure mode: speakersafetyd would complain about corrupted voltage
and current sensing data coming back from one or more codec(s). After some investigation
and more reports, it was found that this was only happening when playing back audio
at 96 kHz.

I<sup>2</sup>S has two main clocks, the bit clock (BCLK) and frame clock (FCLK). BCLK
is the actual data rate, while FCLK pulses for each new word of data. In normal
operation, BCLK is latched on the falling edge of the clock, and data is sampled
from the following rising edge. This relationship can be inverted in some circumstances,
and data is expected to be received on the falling edge of the clock. Naturally, it
follows that any transmitted data should do the opposite; transmit on the falling edge
in normal operation and on the rising edge when BCLK is inverted.

On reset, both TAS2764 and TAS2770 configure themselves to transmit and receive
I<sup>2</sup>S data on the falling and rising edges of BCLK respectively, assuming
a "normal" BCLK polarity. While working on speakersafetyd, we noticed that the TAS2764
driver did not properly configure these settings when BCLK is inverted, and patched it.
We did not do the same for TAS2770, which correctly set the receiving edge but left
the transmit edge at its default value. This resulted in both receive and transmit
happening on the same clock edge on platforms with an inverted BCLK. Platforms such
as ours.

At lower sample rates, this seems to have just worked by coincidence. Once we enabled
96 kHz playback however, things fell apart; the voltage and current sense transmit frames
ended up filled with 1s, causing speakersafetyd to panic and crash. A patch to properly
configure the transmit clock edge on TAS2770 has been merged upstream for Linux 7.4,
and has been shipping in our downstream kernel since version 7.3.7!

## Even more video hardware?
Video processing pipelines are complicated, especially in the embedded world. Many of
the jobs required to turn a stream of bits into a video watchable by human eyes are highly
specialised and require dedicated hardware to do efficiently. We have spoken at length about
AVD[^1], and our efforts to bring you hardware-accelerated
video decoding in Asahi Linux. AVD is only part of the story though; it is only
concerned with taking a compressed video bitstream and unpacking it into a raw (or Apple
Interchange) framebuffer. It does not care about the video's colour space, transfer
function, dimensions, or any other property we may consider important to the video's
watchability. For example, we may pass AVD an AV1 bitstream encoding a video that is
720x576 pixels, using 8-bit semiplanar YCbCr 4:2:0 (also known as NV12), with video-range
colours in the BT.601 colour space. When it decodes this, AVD simply gives us back
a framebuffer with those exact same properties. It cannot do anything else.

This is 2026. No one is plugging their expensive Mac into a 720x576 video-range
display with BT.601 colours. Or maybe you are, and you're using your Mac solely
to emulate retro consoles on a PAL CRT, in which case you can stop reading here ;)

Let's assume you're not doing that though, and you're trying to play this video
on a modern 1440p monitor. That's 2560x1440 pixels, likely using 10-bit full-range
RGB with no chroma subsampling, and---if you have HDR enabled---the BT.2020 colourspace
and PQ[^2] transfer function. If we were to try and display AVD's output without
modification on such a display, it would be a tiny square of washed out, ugly
pixels in the middle of the screen. To make sure the decoded video plays back
properly, we need to do a few things:
  - AVD's output needs to be scaled to the dimensions of the display (or the window
    we're playing the video back in)
  - We need to convert the framebuffer from NV12 to 10-bit RGB
  - The video-range BT.601 colours need to be remapped to full-range BT.2020
  - The BT.1886[^3] transfer function needs to be remapped to PQ

DCP can do some of this work itself. It is capable of limited framebuffer scaling,
as well as colour space, pixel format and transfer function conversion. This is great
if we are directly scanning out AVD's framebuffer on to a DCP plane, however direct
scanout is not viable in all circumstances; any sort of content occluding the
video (a cursor, media player HUD, drop shadow of another window, etc.) will disable
direct scanout and fall back to software compositing. We need another
way to bend the video framebuffer to our will. Falling back on the GPU to do this
is at least guaranteed to work, however this very quickly erases the power savings
enabled by using AVD in the first place. Apple also thought about this, and so gave
us yet another toy to play with: MSR.

We aren't quite sure what MSR stands for, however given its job we think it might
be Media Scaler (and) Rotator. It is an AVD-adjacent hardware block responsible for
scaling, rotation, and various conversions including colour space and transfer
function.

Chaining disparate hardware blocks and video processing stages together into
a decoding pipeline is extremely common, and both V4L2 and VAAPI include support
for this arrangement. Based on reverse engineering work done by R, Sofus has written
an MSR driver for V4L2 and wired up support for it into our VAAPI wrapper, using
the VAAPI Video Processing Pipeline API. This allows VAAPI-aware applications to
discover and make use of MSR when constructing decoding pipelines, offloading work
that may have been destined for the GPU on to more efficient fixed-function
hardware.

## About the trackpad...
Apple's trackpad is actually quite a complex bit of hardware. It is a forcepad/pressurepad,
a type of trackpad with no "traditional" moving parts or buttons. All it can
do is track your contact with its surface and measure the amount of force you're
applying to it.

Since the trackpad itself does not provide any physical feedback to your inputs,
it needs another way to provide haptics. Every Apple trackpad integrates the
Taptic Engine, a force feedback device first developed for the iPhone to replace
its vibration motors and enable finer-grained haptics in response to various events.

The Taptic Engine is essentially a tiny spring-loaded weight pushed around a box
by electromagnetic induction. It is therefore capable of extremely precise and
fast movement. For example, by carefully timing the Taptic
Engine's vibrations, wavefronts can be made to constructively interfere at any
given point on the surface of the trackpad, which is why every click feels like
it comes from directly under your finger. It is also possible to fine-tune the
timbre of the haptics too, making clicks "sound" different depending on the
circumstance. macOS also leverages the Taptic Engine for all sorts of cool
force feedback tricks; when scrubbing through a video in QuickTime or Final
Cut Pro for example, the trackpad will vibrate, simulating the detents of a physical
rotary encoder!

Apple's trackpads also support Force Touch, a feature originating on the iPhone
that differentiates between a "normal" and a "deep" click, where the behaviour
for each can be configured.

All of this functionality is primarily controlled by a blob of firmware running
on an STM32 microcontroller inside the trackpad unit itself. The firmware is
responsible for initialising the trackpad with defaults for things like click
strength and palm rejection. macOS then reconfigures the trackpad
with its own settings, some of which can be fine-tuned by the user in the Settings app.
On Asahi Linux however, we decided to simply rely on the defaults. Reverse engineering
the configuration protocol was not high on the priority list at the time, and
the defaults seemed to us to be good enough. Our users thought different.

Palm rejection specifically was apparently so bad for some folks that a community fix started
doing the rounds, tricking libinput into thinking the trackpad was smaller than
it really is. Luckily for us, [Yicong Hui](https://github.com/hex-64) felt
strongly enough about the problem to look into it and try solving it the correct
way.

Enabled by its complex blob of firmware, the trackpad reports some rather detailed
information in each HID event. It tracks each "contact" with the surface of the
trackpad, and is able to discern whether it is being contacted by your thumb,
a fingertip, or your palm. It also has a state machine for each contact event,
tracking from the first detected touch through to the contact being lifted
off the trackpad's surface. Each HID report emitted by the trackpad contains
both of these data points. Yicong wired up these data points in the hid-magicmouse
driver (which we share with the Magic Trackpad and x86 Macs), and set it up to
both report palm contact to libinput _and_ filter out click events that are
not in one of the "deliberate click" states. This has vastly
improved palm rejection by default on all trackpads, and is shipping now!

But Yicong didn't stop there. The Taptic Engine itself is configured via
HID requests, which can be sent to it over the same interface that the
trackpad sends its own HID reports. Yicong built a HID driver for the
Taptic Engine, allowing it to be initialised properly and configured
similar to how macOS does. Once libinput gains proper support for these
types of trackpads, users will be able to configure not only the pressure
and timbre of click events, but also whether or not to register deep clicks
and what to do with them, effectively bringing Force Touch to Linux!

## KVM3
If you've used qemu-system to emulate an embedded system on a desktop
before, you'll know what a joyless, awful experience it can be. Because QEMU
must _simulate_ the entire system in software, it can be excruciatingly slow,
and you are limited to the basic hardware components that can be emulated for
the given platform.

Before VT-x and AMD-V were introduced around 2006, all VMs were like this[^4].
Hardware-assisted virtualisation and paravirtualisation both make the modern
fast, stable and extensible VM experience we are accustomed to possible. For
this to work however, the hardware platform needs to expose that support and
hypervisors need to be able to make use of it.

On x86 platforms, this is not too difficult. There are for all intents and
purposes only two vendors implementing two sets of hardware and virtualisation
extensions. There are significantly more than two ARM SoC vendors though...

Thankfully, most of what is required to support host-accelerated virtualisation
is architecturally mandated by the ARM spec itself, meaning that application
cores advertising accelerated virtualisation support must conform to the specification.
This theoretically gives hypervisor developers one implementation to target,
making this much easier on them. Most vendors play ball, and most simply use
Arm's IP anyway, whether that be their application cores, their interrupt
controller, or both. Most that is except for Apple, which of course uses neither...

For KVM (the Linux kernel's hypervisor) to work properly on ARM platforms,
it expects SoCs to conform to Arm's specification. This means that the interrupt
controller must support certain features, as must the host application cores.
Apple implements _almost_ everything that is required, however their SoCs do not
use Arm's interrupt controller, nor do they use Arm's Performance Monitoring
Unit (PMU) in their application cores. When a guest queries its virtualised
interrupt controller for SError Interrupt Support (SEIS), it will receive
an answer in the affirmative. Apple's interrupt controller does not do
SEIS however, and so guest VMs explode. Similarly, Apple's application cores
_pretend_ to support Arm's PMUv3 specification when asked, however they do
not and hypervisors will not trap a guest's virtualised PMUv3 register accesses
properly.

Luckily, the Linux kernel allows us to work around these problems by expressing
them as errata, similar to how silicon bugs are dealt with. All supported Apple SoCs
exhibit this behaviour, and as such the kernel already has workarounds in place for
the M1 and M2 series to enable virtualisation. Michael Reeves has
kindly submitted patches upstream to add M3 series support to these workarounds,
enabling the use of hardware-accelerated VMs on all devices with an M3 series
SoC! We are also shipping these patches in our downstream kernel, so VMs should
Just Work there too.

## CCC back on the radar
Being the holiday season, it is of course almost time for another Chaos Communication
Congress! This year's should be pretty interesting, given the... uhh, eventful...
few months most of the world has had in regards to cybersecurity and communications
technologies.

Asahi will be once again represented, this time in two capacities! Lukas Radermacher,
a PhD student who has been working with Sven, will be presenting a [talk](https://events.ccc.de/congress/2026/hub/en/event/40c3-3316-virtualizing-and-understanding-apple-s-secure-page-table-monitor-on-m1n1-to-support-asahi-linux/)
on SPTM and how we managed to work our way around it as an obstacle to reverse
engineering M4 and newer hardware. Be sure to check it out!

In addition to Lukas's talk, we will also be hosting an Assembly. Sven, Janne,
Yureka and Alyssa Milburn will all be in attendance, so be sure to stop by and
say hello if you're around.

## ...and a happy new year
2026 has been hectic. We have finally seen the fruits of our upstreaming
efforts start to pay off, which enabled us to turn our attention back on hardware
enablement. Some highlights from this year include:
  - M3 series support
  - Hardware-accelerated video decoding
  - Experimental DisplayPort and Thunderbolt support
  - 120 Hz refresh rate support on MacBook Pros
  - Light sensor support
  - Greatly improved speaker and microphone quality
  - Massively improved battery life on most supported devices
  - Experiments with variable refresh rate and HDR support
  - Direct scanout support for videos and gaming

We've got even more planned for next year, so stay tuned for updates! Of
course, nothing we do would be remotely possible without our generous
supporters on both [OpenCollective](https://opencollective.com/asahilinux) and
[GitHub Sponsors](https://github.com/sponsors/AsahiLinux). For the past two
years, they have helped us keep the lights on and procure the (very expensive)
hardware required to do our work. We sincerely thank each and every one of you
both past and present, and hope we can continue to count on your support in
2027 and beyond!

[^1]: Apple Video Decoder
[^2]: Perceptual Quantiser, the de-facto standard transfer function for HDR displays and content
[^3]: Analogue video using the BT.601 colourspace had no defined transfer function, however
      BT.1886 was standardised alongside BT.709 to be the digital-native equivalent of
      standard definition analogue video playing back on a CRT, and is used when playing
      back digitised BT.601 content. BT.1886 is also sometimes referred to as gamma 2.4.
[^4]: Yes yes, System/370 and VM/CMS and LPAR. Big Iron doesn't count.
