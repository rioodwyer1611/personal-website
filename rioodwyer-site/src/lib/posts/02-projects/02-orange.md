---
title: ORANGE
---

__1st Place @ Tanda Hackathon__

This one was a fun one. Last minute, I was given the opportunity to join my two good friends, Siddhant Malik and Peter Ma, as they took on the Tanda Hackathon. It was a really fun experience and I am thankful for the sheer amount of food and drinks that I managed to steal from the work fridges and tab at the Osborne.

__The Design Process:__

We walked into this competition with a scattering of goals and a bag of parts, including an old touch screen monitor that we had skinned for its screen, a couple different boards, Peter's brother's 3D printer and less than 24 hours. Given the recent release of the new touchscreen mac, and its steep $1300 upcharge, we decided that a cost-effective (and actually useful) touch screen clip on was the best way to go. Equally, the name 'Orange' was a last minute decision to poke a little bit of fun at the megacorp we were copying.

__The Technical Stuff:__

- Swift (Mac Application for Gesture Integration)
- C#
- Anthropic API Key
- OpenSCAD (3D-printed frame)
- HTML (Website)

Clips onto the existing magnets in the top corners of your mac using magnetic strips. The glass touchscreen panel sits in a 3D-printed lid. The current prototype requires a USB connection to connect the ILITEK controller (which reads the PCAP (projected-capacitive) sensor) and the laptop so touch inputs can be registered.

A swift app sits on top of this, allowing for the main three finger hold action which brings up the action scroll wheel.


__Still to go:__


- Looking to remove the USB cable required to use the hardware. 
- Find a way to reduce the weight of the case, so even older macs with weaker hinges can use the product.
- Find an alternative to a Claude API key, or even just hide the integration from clients.
- Potentially look to launch this as a product under UQ Ventures.

[Check out our website for this product here!](https://orangetouch.vercel.app)
![Orange Summary Video](/post-images/orange-images/orange-film.mp4#t=4 "A quick video on what our prototype actually does.")
![What it does](/post-images/orange-images/what-it-does.png "The project features a really simple gesture integration to go alongside the touch screen. Due to time constraints, the features were assisted by the use of a claude API but a lot of these would be better fleshed out with native features to reduce the cost and speed of the integration.")
![Showcase of gesture](/post-images/orange-images/circle-to-ask.mp4 "Here's a quick video of my mate using the touchscreen.")
![Usage simplified](/post-images/orange-images/use.png "A simple showcase of the usage from the previous video.")
![Project components](/post-images/orange-images/kit.png "A short description of the hardware components used in this project.")
![Frame setup](/post-images/orange-images/frame.png "A quick showing of what the prototype frame actually consists of.")
