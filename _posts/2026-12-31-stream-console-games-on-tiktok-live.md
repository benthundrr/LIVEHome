---
title: "How to stream console games on TikTok LIVE"
accent: "on TikTok LIVE"
seo_title: "How to Stream Console Games on TikTok LIVE | THUNDRR"
description: "Stream console games on TikTok LIVE with a capture card and LIVE Studio, from connecting HDMI cables to setting up audio and testing your stream."
summary: "Connect your console to LIVE Studio with a capture card, then set up video and audio."
date: 2026-12-31
last_modified_at: 2027-01-02
icon: growth
image: "/assets/img/og/stream-console-games-on-tiktok-live.jpg"
cover_title: "Console games on TikTok LIVE"
quick_answer: "TikTok's guide to streaming console games uses a capture card to send your console's HDMI video and audio to LIVE Studio on a computer. Connect the console to the capture card, connect the card to your computer, and add a Capture card source in LIVE Studio. Then add your microphone and make a test recording before you go LIVE."
takeaways:
  - "You need a console with HDMI output, a compatible capture card, cables, and a PC running LIVE Studio."
  - "HDMI passthrough lets you play on a separate TV or monitor and avoid the preview delay in LIVE Studio."
  - "Add your console under Add source, then Capture card, in a LIVE Studio scene."
  - "Capture game audio through one path to prevent viewers from hearing an echo."
  - "Make a local test recording and play it back before you go LIVE."
faq:
  - q: "Can I plug my console straight into my laptop for TikTok LIVE?"
    a: "Usually that won't work, because most laptop HDMI ports are outputs. TikTok explains that an external capture card provides the input the computer needs to receive your console's video."
  - q: "Do I need a second screen to stream console games?"
    a: "You can play while watching the LIVE Studio preview on your PC monitor. A second TV or gaming monitor connected through a capture card with HDMI passthrough avoids the preview delay."
  - q: "Why is there an echo in my console LIVE?"
    a: "Viewers may hear an echo or duplicate audio if LIVE Studio captures the same sound through both the capture card and desktop audio. Capture game audio through one path whenever possible, and consider wearing headphones so game audio doesn't leak into your microphone."
  - q: "Why did my game audio disappear after I plugged in a headset?"
    a: "A headset connected to your console or controller can change where the console sends game audio. If the game-audio meter in LIVE Studio stops responding, check whether the console has redirected audio away from HDMI."
  - q: "Why can't LIVE Studio open my capture card?"
    a: "Some capture cards cannot be opened by multiple programs at once. Close other applications using the card, install the manufacturer's driver or software if required, and select the card again from the device list."
---

## What you need to stream console games on TikTok LIVE

TikTok's [console connection guide](https://www.tiktok.com/live/studio/help/article/Get-started-with-your-first-LIVE/Capture-card-connection-guidelines-for-going-LIVE-with-console-games), updated November 12, 2026, explains how to go LIVE with a console in LIVE Studio. A capture card brings gameplay from your console into your PC, where you can add commentary, a camera, and overlays.

You'll need a console with HDMI output, one HDMI cable, a compatible capture card, and the PC you'll use to go LIVE. An external USB capture card also needs its recommended USB data cable. If you want to play on a separate TV or gaming monitor, add a second HDMI cable and choose a card with HDMI passthrough.

- **External USB capture card** Connects to the console with HDMI and to your PC with a USB data cable.
- **Internal PCIe capture card** Installs in a compatible slot inside your computer, so check slot requirements, case space, and driver compatibility first.
{: .cards}

Before buying a card, compare its capture resolution and frame rate with the quality you want to stream. A card advertised with 4K passthrough can still be limited to 1080p capture. TikTok explains that passthrough describes what your gaming display receives, which may differ from what your viewers see.

## Connect your console and capture card

TikTok describes two viewing setups. Both send the game to your PC, and they differ in where you watch while you play.

1. **Connect the console** Run an HDMI cable from the console's HDMI output to HDMI IN on the capture card.
2. **Connect the card to your PC** Use the card's recommended connection, USB or PCIe, depending on the type.
3. **Choose where to watch** Play from the LIVE Studio preview on your PC, or run a second HDMI cable from the card's HDMI OUT to a TV or gaming monitor and select that input on the display.
{: .steps}

| Setup | Where you watch the game | What to know |
|---|---|---|
| Single-screen preview | LIVE Studio on your PC monitor | Needs only the console, capture card, and PC |
| Dual-screen passthrough | A separate TV or gaming monitor | Needs a card with HDMI OUT and a second HDMI cable |

Passthrough avoids the preview delay in LIVE Studio, which TikTok says makes controller inputs feel more responsive, especially in racing, fighting, rhythm, and competitive action games. Your PC screen stays free for chat, scenes, and LIVE controls. A card without HDMI OUT can't provide this setup.

For the first setup, connect an external capture card directly to a suitable USB port and avoid USB hubs. Use the cable supplied with the card or one rated for the required data speed. Some USB-C cables only charge or transfer data slowly, even though the plug looks the same.


## Add your console to LIVE Studio

Start with a simple scene containing only the game. TikTok recommends this because it makes hardware problems easier to separate from software load.

1. **Add the source** Under the selected scene in LIVE Studio, click Add source, then Capture card.
2. **Select the device** In Video device, choose your capture card, and install its manufacturer's driver or software if required.
3. **Set video options** Choose a supported Resolution, FPS, and Video format, then set Color range and Color space.
4. **Fit the image** Fit the game to the scene so the whole picture is visible without stretching.
{: .steps}

These settings come from TikTok's [capture card source guide](https://www.tiktok.com/live/studio/help/article/Get-started-with-your-first-LIVE/Add-a-capture-card-source). If viewers see black bars around your game on their phones, see [why your TikTok LIVE has black bars](/blog/tiktok-live-black-bars/). If the game is already on your PC, see [how to share your computer screen on TikTok LIVE](/blog/share-computer-screen-tiktok-live/).

For a first test, TikTok suggests 1080p at 60 Hz with SDR output, if every device in the chain supports it. If you're unsure about compatibility, temporarily turn off HDR, VRR, and 120 Hz output. A mismatch between HDR and SDR can make colors look washed out or make bright areas too bright.

Capture settings and LIVE output settings are separate. For example, you can capture gameplay at 1080p60 and set your LIVE output to 720p60 if your internet connection can't reliably support the higher output.

{% include cta.html title="Building a gaming LIVE?" text="THUNDRR is a TikTok creator network of 1,500+ creators. Joining is free, with no fee and no contract, and THUNDRR takes no cut of your Diamonds." %}

## Set up game audio and your microphone

Game audio usually travels through the console's HDMI connection to the capture card. Depending on your card and software, it may appear as part of the video source or as a separate audio input. In the capture card source, use Audio capture to select the audio signal connected to your card.

Start a game and watch the game-audio meter in LIVE Studio. If it doesn't respond and you're wearing a headset plugged into the console or controller, check whether the console has redirected audio away from HDMI.

Add your microphone as a separate source. TikTok's [microphone guide](https://www.tiktok.com/live/studio/help/article/Get-started-with-your-first-LIVE/Connect-to-your-microphone) says to click the audio mixer button in the control bar, click Add in the Microphones section, and select your microphone. Adjust the levels so your voice is clearly audible above the game without clipping or distortion.

> **Tip** TikTok recommends capturing game audio through one path whenever possible. If both the capture card and desktop audio capture the same sound, viewers may hear an echo. Headphones also help keep game audio from reaching your microphone.
{: .callout .tip}

The capture card's Audio output mode controls who hears the captured audio. Capture audio only sends it to your viewers, while the two Output audio options also send it to your speakers. If your game or setup includes music, review [can you play music on TikTok LIVE?](/blog/can-you-play-music-on-tiktok-live/)

## Test your console LIVE and fix common problems

Make a local recording of a few minutes with gameplay, commentary, and any webcam you plan to use, then play it back with headphones. TikTok notes that a working preview doesn't necessarily mean your audio, encoding, or LIVE is working correctly.

- **Motion** Watch fast-moving gameplay for stuttering and check that your gaming display stays responsive.
- **Sound** Make sure game audio and your voice are clear, without echo or clipping.
- **Picture and timing** Check color, framing, and whether audio stays in sync with video.
- **Broadcast** A local recording doesn't test your internet upload or LIVE connection.
{: .cards}

To check timing, record a distinct in-game sound. If the audio and video don't match, adjust the audio delay based on the recording by delaying whichever one arrives earlier.

| Problem | What to check |
|---|---|
| No image | HDMI IN and HDMI OUT connections, the selected display input, and the console's output mode |
| Passthrough works but the PC preview is black | USB connection, device selection, drivers, and software access to the card |
| Capture stutters or disconnects | Original USB cable, a direct USB connection, fewer devices sharing the connection, or a lower capture resolution or frame rate |
| Local recording is smooth but the LIVE drops frames | Upload bandwidth or encoder load |
| Only lower capture modes are available | Cable, USB port, and capture card specifications |

A capture card and a webcam can both need a lot of USB bandwidth. If your capture becomes unstable, disconnect other USB devices and test again, then try the webcam in another port. For broader stream problems, see [TikTok LIVE lagging or no sound](/blog/tiktok-live-lagging/).

Once the basic setup is reliable, add higher resolutions, a camera, and overlays one at a time. You can use a webcam, or [your phone as a TikTok LIVE camera](/blog/use-phone-as-tiktok-live-camera/). Connecting a capture card doesn't start a LIVE on its own. If you also play on your phone, see [how to stream mobile games on TikTok LIVE](/blog/stream-mobile-games-on-tiktok-live/).

## Where THUNDRR fits

THUNDRR is a TikTok LIVE agency founded by Andrew Andrawes. It has been a TikTok creator network since 2022 and works with 1,500+ creators.

- **1,500+** creators in the network
- **2022** the year THUNDRR started as a TikTok creator network
{: .stats}

Joining is free, with no fee and no contract, and THUNDRR takes no cut of your Diamonds. Every creator gets a dedicated creator manager, one tap away in app messages in the THUNDRR app, plus battles and tournaments hosted by THUNDRR.

In the THUNDRR app, you can look back at LIVE recaps and performance history after your gaming sessions.

[Apply to join THUNDRR](https://www.thundrr.co/join/){: .button}
