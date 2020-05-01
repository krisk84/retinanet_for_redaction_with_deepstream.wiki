# I stumbled through it so you don't have to!

Skip to [deployment](https://github.com/krisk84/retinanet-examples/wiki) on a Jetson device if you want to get right to it.

## History

I was intrigued with [this post](https://devblogs.nvidia.com/real-time-redaction-app-nvidia-deepstream-part-1-training/) to go a little deeper with some of my Jetson hardware and get into training. Let's (briefly) start with some personal history.

In 1995 my family bought an IBM Aptiva from a local Radio Shack (for $2500) and I remember being AMAZED that it had 16MB of RAM, a Pentium 100 and 1 GB (a whole GIGABYTE) hard drive. About right for the time but compiling the Linux kernel was still an overnight thing and it seemed as though hardware would never catch up. Even the RAM was an upgrade and I still remember a direct quote from my dad while attempting it: **"I only wish I could meet the sadomasochistic son-of-a-bitch who designed this thing"**. I was eleven years old and while technically that may seem profane it was one of many early vocabulary lessons that I'm now very grateful for!

Fast forward to the 2010s and for most tasks a $300 laptop from anywhere can do just about everything and anything. Finally hardware had eclipsed software and that (largely) maintained until now. Or so I thought...

Overall this project was deeply humbling (DEEP - see what I did there?) Just when you think you have hot hardware you follow a how-to using a DGX-1 (MSRP - $130K, four years ago) and feel pretty small. I was tempted to do what you're intended to do and fire up a GPU/TPU instance on $CLOUDPROVIDEROFCHOICE but when I saw the pricing estimates I came back around to running it at home with what I had pretty quickly... Here's what happened. 

## System Configuration

- Supermicro X10DAI in a Supermicro SYS-7048A-T
- Dual Xeon E5-2697 v3 (actually remarkably similar to the DGX-1)
- 256GB RAM (HALF the DGX-1)
- Intel P3600 1.1 TB NVMe SSD
- Dual EVGA GeForce GTX 1080 Ti SC2 GAMING GPUs (Not even CLOSE to EIGHT Tesla V100s...)
- 6 TB of network attached storage via 10gig-E (Intel 82599 and Cisco 3750X), mounted via NFS
- Awful middle-America DOCSIS residential Internet access from the local monopoly with the cheapest possible option (200/10, allegedly)

Again, not bad, right?

## Training

I intend for the resulting model to run on either a Jetson Nano or AGX with the latest Jetpack. Even though L4T 32 with Jetpack 4.3 was released last year Nvidia still writes their blog posts in 2020 based on much earlier releases for some inexplicable reason. Or maybe they're a huge corporation and there's some byzantine bureaucracy and resulting latency for blog posts to be published?! Anyway, all of my Github forks default to branches targeting recent Jetpack releases. Stumble #1.

Then you need to get the [Open Images](https://storage.googleapis.com/openimages/web/index.html) dataset. By the time you're done it uses more than 1 TB of storage... Enter monopoly internet and slow-ass NAS storage over NFS (which performs HORRIBLY on small files like these, I discovered). That's a few quarantine days gone.

In the end what you REALLY need is the faces dataset (roughly 300K faces) which is actually about 100 GB and somewhat reasonable. I've cultivated it but it's still uploading to Azure blob storage (currently upset with Amazon) but I'll update this Wiki and the repo with a link when it's done. Shoutout to my guy Dave Taht who has done amazing BufferBloat work with the SQM stuff in OpenWRT so my link wasn't completely unusable during this!

Anyway, I'm instantly transported back to 1995 when I mash "ENTER" to execute a command in a terminal and come back 12 hours later only to find out the Nvidia repo is out of date/sync and python blew up on something or another. Literally timing my sleep schedule by python... Easily the most time consuming process of this entire endeavor and the reason for the dramatic intro ("I stumbled through it so you don't have to"). But you dear reader don't worry, ya boi got through it with Google and copy-paste from StackOverflow, classic "developer" moves to fix this python stuff.

After a few days and once I had finally shuffled around my dataset we could get down to the fun stuff - working these "blinged-out LED ricer gamer" Nvidia GPUs to do some training (and burn some coal at a power plant somewhere).

I did some fourth-grade math (about all I'm good for) and moved around the iterations and milestones. Because I don't have a DGX-1 and we all die eventually I didn't think I could wait for 60K iterations. Based on Nvidia's data:
![this graph](https://devblogs.nvidia.com/wp-content/uploads/2020/01/image4-e1581466282623-768x415.png) 

30K iterations seemed "good enough" for me.

When I installed the 1080 Tis in the Supermicro I was deeply concerned about the PCI-E slot layout. Long story short you basically sandwich them next to each other close enough that the fans rub unless you MacGyver a spacer from an HDMI plug to separate them... One 16x PCI-E 3.0 slot per CPU but WHY WHY WHY Supermicro did you have to put them next to each other?!?!? I also never thought I'd have to research when plastic melts (because your GPUs are reporting internal temps of ~75 C). I am my father's son so what else could I possibly say out loud?! **"I only wish I could meet the sadomasochistic son-of-a-bitch who designed this thing"**.

## Performance

After some very, very basic performance tests with various batch numbers I got to a place where I could fill practically all of the GPU RAM and come up with more than decent performance stats. Running currently:

focal loss: 0.104, box loss: 0.083, 1.159s/30-batch (fw: 0.472s, bw: 0.682s), 25.9 im/s, lr: 3e-05

Let's check on things:
![top](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/raw/Jetpack4.3/top.png)

![meminfo](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/raw/Jetpack4.3/meminfo.png)

...the CPUs are sleeping (relatively speaking) but that's still roughly 235GB of RAM!!!! 110 cores with hyperthreading and 256GB of RAM. The kid in that Radio Shack from 1995 can't comprehend these numbers.

![nvidiasmi](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/raw/Jetpack4.3/nvidiasmi.png)

Most amazingly according to nvidia-smi I'm using about 500 watts between the two, all in about four vertical inches (thanks again for that genius motherboard layout, Supermicro)... I had to take the side panel off and rig up a box fan. Again, 1995 all over... (I put her on a Wemo insight integrated to my Home Assistant instance so I could track costs with kWh). Total system power draw from the outlet: 700 watts.

This is clearly going to take a while, time to get some sleep and come back later to check on this thing...

![traintime](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/raw/Jetpack4.3/traintime.png)

As seen in the above screenshot it took almost exactly 10 hours to train with my current hardware configuration. Because I'm running 30K iterations instead of the Nvidia DGX-1 sample run of 60K iterations my fourth-grade math skills tell me it should take 20 hours or so to train 60K. Really not that bad and pretty amazing to me that eight Tesla V100s are "only" 2.5x faster than two 1080 Tis!

## Cost

Buuut what about power consumption/operating costs you ask? Last I checked the "residential average" for electricity costs in the US are about $0.07 / kWh. As noted before, rounding up my system power consumption from the outlet training this model used about 7K watts total (700 watts per hour, 10 hours). Using the nationwide average the power costs for training this model were roughly $0.49. Less than $0.50! The last thing I remember buying for $0.50 was a soda from a vending machine (in 1995)... Even when you factor in my additional fans, likely higher household air conditioning runtime, etc I think it's pretty safe to say this is an extremely economical way to run training scenarios at this scale.

**UPDATE:**

To verify that training time scales linearly with the number of iterations I put the time in and did a run for 60K iterations:

![traintime60](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/raw/Jetpack4.3/traintime60.png)

## Training Summary

Roughly 20 hours of runtime and total energy cost of almost exactly $1.

Next up, exporting and deploying the model for Jetson edge hardware!

## Deployment
Follow the instructions from my retinanet-examples [wiki](https://github.com/krisk84/retinanet-examples/wiki)