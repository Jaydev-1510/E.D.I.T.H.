---
title: "E.D.I.T.H."
github: "https://github.com/Jaydev-1510/E.D.I.T.H."
description: "Hardware security key, USB-C this time :)"
created_at: "2026-12-19"
total_time: "11h"
---

# December 19, 2026: Got time today to speed run the schematic
<!-- fabricate:entry 6914 -->

Earlier I built the project [Bitkey](https://github.com/Jaydev-1510/BitKey). It uses RP2354 (RP2350 + built in Flash) which allowed me to make it very compact. It literally saved my life when I was locked out of my GitHub due to missing 2FA methods. I had lost hope of recovering gh account but I remembered I have added it as passkey for gh, my Mac didn't recognize it but my phone did and I got gh back. It made realize its value.

I had to use my MacBook usb hub to attach it to phone, and its then I realize I really need usb -c security key. Also, I was not able to find my Bitkey, so I decided to get this project done asap. I am naming this project E.D.I.T.H because this key is really a hero.

Today, I speed ran the schematic, using the earlier components only but a usb c this time. I had used https://lrks.github.io/jlcpcb-economic-parts/ to find JLC basic parts. It was really hard to do hardware after a big break and it was time taking getting used to. I have completed the schematic. Here it is -

![Schematic](https://fabricate.hackclub-assets.com/f9a35a6bc0295e54393b1ee4c410f1dfdd387a9bd6f18b387090146d77096e1c/image-png/SCH_Schematic1_1-P1_2026-12-19.png)

**Total time spent: 2h**

# December 20, 2026: Reviewed and beautified the schematic before routing
<!-- fabricate:entry 7044 -->

I have worked with usb c before. While reviewing I realized it had only one CC pin. I thought it was a problem but then I realized it usb c only 1 side pins are required for low speed transfers as female side has both the side pins.

I was unsure about the LDO I had chosen was the cheapest, so I asked chatGPT to find the cheapest one and I found one which has same specs but cheaper but uses 10uF caps. Here's the updated part:

![LDO- schematic](https://fabricate.hackclub-assets.com/1424ae544e3c3fc94bce08d841f21146c88cf7d793ba15137c339349e4ff15b0/image-png/image.png)

I forgot to mention yesterday that instead of GPIO 19 as earlier in bit key, I am planning to do smth different. I will show this during routing of the PCB

![LED - schmeatic](https://fabricate.hackclub-assets.com/d6c0ee2665bd978ffcd0db0891658dfdaca2c4771ae25dac76006d1ec61d61cb/image-png/image.png)

Also, I beautified the schematic and added a title. Here:

![Schematic](https://fabricate.hackclub-assets.com/f7c29320a0c15106967dbe09299137584f37c61771f7fac67cb4b21d00c2782a/image-png/SCH_Schematic1_1-P1_2026-12-20.png)

**Total time spent: 30m**

# December 21, 2026: Started routing the PCB
<!-- fabricate:entry 7180 -->

okay, finally I have started the best and worst part of PCB designing, routing. I completed the most of the work only power and few capacitors and the led is remaining. I think I have managed to make it even more compact ig then the previous version. this is also be going to a 2 layer board. here the progress:

![PCB](https://fabricate.hackclub-assets.com/cb6be62e0738dfb25447bcaca49abd25e5e3173afe504b7ffb3e5e433b24a09b/image-png/image.png)

This is what I was talking about:
![](https://fabricate.hackclub-assets.com/d1457bf1dcc1e5afd936cea61bbae16e0e49c6ba62ea6ec0ea3bdf7de1fa0a88/image-png/image.png)

I can easily route the LED to GPIO 13 by routing between the capacitor. It is the same footprint used here in

![](https://fabricate.hackclub-assets.com/742b08fa468a391317699459bf7b799b27575faaee03a58d2d5247e7dda6049a/image-png/image.png)

the official raspberry pi guide also does this like tis only.

also I designed a logo for the silkscreen of the board which is also the banner of this project. I got tired of routing so I made this. how's it?

![](https://fabricate.hackclub-assets.com/d85e8c271e64918855e55b461afd1ec1cfe7611bbcd08ee36b39174c5adceec6/image-png/Group%201.png)

**Total time spent: 2h 30m**

# December 21, 2026 (entry 2): Completed the PCB!
<!-- fabricate:entry 7237 -->

Completed the routing of the PCB and I discovered something cool in EasyEDA Pro!!!!!
are you ready? here you go

![](https://fabricate.hackclub-assets.com/0e499918d4a14ee075b9f5543e9e1624f42f5e367afec7c3967a797d37766969/image-png/3D_PCB1_2026-12-21.png)
![](https://fabricate.hackclub-assets.com/4f855eed443883d273a9eb73364bb62e4c4c94f64cab6fc38cc5bede331b220b/image-png/3D_PCB1_2026-12-21-3.png)
![](https://fabricate.hackclub-assets.com/52d81f336958e78407f3052063abe0397d5aa94514b3729a1d612352e1ffdae7/image-png/3D_PCB1_2026-12-21-2.png)

yes, eased now has an option to generate ray tracing 3D models :3 and it looks so sick!!!
I completed the the PCB and added the EDITH logo I made in figma here are the PCB images
Also, I think I'll design a 3D shell this time for the key. this time I have used a copper zone instead of traces for 5V from USB. Instead of rounded corners it has fillets and especially near the button so that I can easily identify it with my fingers. I don't think I can make it more compact (12*21 mm) without going for dual sided assembly. I will update on GitHub and add costs by tomorrow. I am so happy how this came out.

![](https://fabricate.hackclub-assets.com/8f006a0d6e0066bc2093de5c295f430e10e0af6e58ba78acd30c8f07a759e57d/image-png/PCB_PCB1_2026-12-21.png)
![](https://fabricate.hackclub-assets.com/a0f22fd76a03c9b77d4cfea4f3b64d440bbf09ef270bf5a4ae74e51942c77d1d/image-png/PCB_PCB1_2026-12-21-2.png)
![](https://fabricate.hackclub-assets.com/083d9bb9127359522dc923393b07886939feffc5d380ce9cd6e0b53cffed89c9/image-png/PCB_PCB1_2026-12-21-3.png)

**Total time spent: 2h**

# December 22, 2026: Made an enclosure for the PCB
<!-- fabricate:entry 7377 -->

I think I have completed the project itself! Just made this case in onshape and learnt so much new today! Well there is less to tell and more to show. Its a case that snaps onto the PCB covering top while the bottom silkscreen is visible and leaving gap for LED glow which I will show it in a blender render. Also, I am planning to change the blue LED to yellow/golden.

![](https://fabricate.hackclub-assets.com/09d90f5d4d86461f646cb47179246db3eaad2595c55fcd38c712a0eac7503fbe/image-png/image.png)
![](https://fabricate.hackclub-assets.com/2fd075697ba4906d542a25f3a1a3bdc2da328765f81dc4d7ddb94cdf723d3fc9/image-png/image.png)
![](https://fabricate.hackclub-assets.com/45324c2da977a02e0394d29c68f0e4f204da3f9be2b352b0bfe2e0e8c5d15246/image-png/image.png)
![](https://fabricate.hackclub-assets.com/41c78ec0b3d6c8ce9d7dd55ab6545e5698a5576e91e7a2b1b225beb2ee6d816d/image-png/image.png)

**Total time spent: 2h 30m**

# December 23, 2026: Completed the project
<!-- fabricate:entry 7489 -->

Added everything from PCB files, 3D renders to production files to the GitHub repository. Also wrote a readme for the project with a custom hero image of the key. I also changed the blue led to gold-yellow colored one for more premium look:

![](https://fabricate.hackclub-assets.com/4eb3606b79c0b76acded2656924dfcd9f2a451db2e395fe748fea90301bb4e19/image-png/image.png)

I will now sync GitHub journal and ship this project!

Here are the costs:
![](https://fabricate.hackclub-assets.com/d5409fcdbe2e8b7175fc7bcb562a06c1b38c77c1882ae236e2d63b8bd30195e3/image-png/image.png)

this thing costs 100 USD though I chose max basic parts possible. I have a 40 USD coupon so no worries. Also though the cap for tier 4 is 50 USD but I think my project tier should be like 3.5 or so.

**Total time spent: 1h**

# December 23, 2026 (entry 2): Completed shipping checks
<!-- fabricate:entry 7499 -->

Optimized GitHub repo to pass various checks before shipping the project. Also adding a combined cart total of 3DP and PCBA. Its time to ship the project.

![](https://fabricate.hackclub-assets.com/159791da60eeb214f56dcf5554bcd06ab46d6c09df5b2044ef120621c1cfb466/image-png/image.png)

**Total time spent: 30m**
