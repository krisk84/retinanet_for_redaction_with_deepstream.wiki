``Welcome to the retinanet_for_redaction_with_deepstream wiki!

I stumbled through it so you don't have to!

I was intrigued with [this post](https://devblogs.nvidia.com/real-time-redaction-app-nvidia-deepstream-part-1-training/) to go a little deeper with some of my Jetson hardware and get into training. Let's (briefly) start with some personal history.

In 1995 my family bought an IBM Aptiva from a local Radio Shack (for $2500) and I remember being AMAZED that it had 16MB of RAM, a Pentium 100 and 1 GB (a whole GIGABYTE) hard drive. About right for the time but compiling the Linux kernel was still an overnight thing and it seemed as though hardware would never catch up.

Fast forward to the 2010s and for most tasks a $300 laptop from anywhere can do just about everything and anything. Finally hardware had eclipsed software and that (largely) maintained until now. Or so I thought...

Overall this project was deeply humbling (DEEP - see what I did there?) Just when you think you have hot hardware you follow a how-to using a DGX-1 (MSRP - $130K, four years ago) and feel pretty small. I was tempted to do what you're intended to do and fire up a GPU/TPU instance on $CLOUDPROVIDEROFCHOICE but when I saw the pricing estimates I came back around to running it at home with what I had pretty quickly... Here's what happened. First, my overall configuration:

- Supermicro X10DAI in a Supermicro SYS-7048A-T
- Dual Xeon E5-2697 v3 (actually remarkably similar to the DGX-1)
- 256GB RAM (HALF the DGX-1)
- Intel P3600 1.1 TB NVMe SSD
- Dual EVGA GeForce GTX 1080 Ti SC2 GAMING GPUs (Not even CLOSE to EIGHT Tesla V100s...)
- 6 TB of network attached storage via 10gig-E (Intel 82599 and Cisco 3750X), mounted via NFS
- Awful middle-America DOCSIS residential Internet access from the local monopoly with the cheapest possible option (200/10, allegedly)

Again, not bad, right?

I intend for the resulting model to run on either a Jetson Nano or AGX with the latest Jetpack. Even though L4T 32 with Jetpack 4.3 was released last year Nvidia still writes their blog posts in 2020 based on much earlier releases for some inexplicable reason. Or maybe they're a huge corporation and there's some byzantine bureaucracy and resulting latency for blog posts to be published?! Anyway, all of my Github forks default to branches targeting recent Jetpack releases. Stumble #1.

Then you need to get the [Open Images](https://storage.googleapis.com/openimages/web/index.html) dataset. By the time you're done it uses more than 1 TB of storage... Enter monopoly internet and slow-ass NAS storage over NFS (which performs HORRIBLY on small files like these, I discovered). That's a few quarantine days.

In the end what you REALLY need is the faces dataset (roughly 300K faces) which is actually about 100 GB and somewhat reasonable. I've cultivated it but it's still uploading to Azure blob storage (currently upset with Amazon) but I'll update this Wiki and the repo with a link when it's done. Shoutout to my guy Dave Taht who has done amazing BufferBloat work with the SQM stuff in OpenWRT so my link wasn't completely unusable during this)!

Anyway, I'm instantly transported back to 1995 when I mash "ENTER" to execute a command in a terminal and come back 12 hours later only to find out the Nvidia repo is out of date/sync and python blew up on something or another. Literally timing my sleep schedule by python... Easily the most time consuming process of this entire endeavor and the reason for the dramatic intro ("I stumbled through it so you don't have to"). But you dear reader don't worry, ya boi got through it with Google and copy-paste from StackOverflow, classic "developer" moves to fix this python stuff.

After a few days and once I had finally shuffled around my dataset we could get down to the fun stuff - working these "blinged-out LED ricer gamer" Nvidia GPUs to do some training (and burn some coal at a power plant somewhere).

I did some fourth-grade math (about all I'm good for) and moved around the iterations and milestones. Because I don't have a DGX-1 and we all die eventually I didn't think I could wait for 60K. Based on [this graph](https://devblogs.nvidia.com/wp-content/uploads/2020/01/image4-e1581466282623-768x415.png) 30K iterations seemed "good enough" for me.

When I installed the 1080 Tis in the Supermicro I was deeply concerned about the PCI-E slot layout. Long story short you basically sandwich them next to each other close enough that the fans rub unless you MacGyver a spacer from an HDMI plug to separate them... One 16x PCI-E 3.0 slot per CPU but WHY WHY WHY Supermicro did you have to put them next to each other?!?!? I also never thought I'd have to research when plastic melts (because your GPUs are reporting internal temps of ~75 C).

After some very, very basic performance tests with various batch numbers I got to a place where I could fill practically all of the GPU RAM and come up with more than decent performance stats. Running currently:

focal loss: 0.104, box loss: 0.083, 1.159s/30-batch (fw: 0.472s, bw: 0.682s), 25.9 im/s, lr: 3e-05

Let's check on things:
``kris@ls:~$ top -b -n1 | head -n20
top - 17:34:50 up  2:25,  6 users,  load average: 5.31, 5.43, 4.96
Tasks: 675 total,   3 running, 392 sleeping,   0 stopped,   0 zombie
%Cpu(s):  4.9 us,  1.7 sy,  0.0 ni, 93.3 id,  0.1 wa,  0.0 hi,  0.1 si,  0.0 st
KiB Mem : 26407833+total, 28198616 free, 15523860 used, 22035587+buff/cache
KiB Swap:        0 total,        0 free,        0 used. 24429364+avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 7779 root      20   0 15.111g 1.911g 166776 S 100.0  0.8  39:43.23 python
 7643 root      20   0 38.927g 4.481g 1.691g R  94.4  1.8 153:55.62 python
 7644 root      20   0 38.432g 4.429g 1.714g R  94.4  1.8 152:48.97 python
 4174 root      20   0       0      0      0 S  22.2  0.0  22:19.47 nv_queue
 4975 root      20   0       0      0      0 S  11.1  0.0  21:25.48 nv_queue
24560 kris      20   0   44600   4436   3340 R  11.1  0.0   0:00.04 top
   12 root      20   0       0      0      0 I   5.6  0.0   0:12.55 rcu_sched
    1 root      20   0  226176   9852   6788 S   0.0  0.0   0:03.48 systemd
    2 root      20   0       0      0      0 S   0.0  0.0   0:00.02 kthreadd
    3 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 rcu_gp
    4 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 rcu_par_gp
    6 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kworker/0:0H-kb
    7 root      20   0       0      0      0 I   0.0  0.0   0:00.15 kworker/0:1-eve

kris@ls:~$ head -n4 /proc/meminfo 
MemTotal:       264078340 kB
MemFree:        28190344 kB
MemAvailable:   244364464 kB
Buffers:          233408 kB
``
...the CPUs are sleeping (relatively speaking) but that's still roughly 235GB of RAM!!!! 110 cores with hyperthreading and 256GB of RAM. The kid in that Radio Shack from 1995 can't comprehend these numbers.
``
kris@ls:~$ nvidia-smi
Sat Apr 25 17:37:16 2020       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 440.82       Driver Version: 440.82       CUDA Version: 10.2     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX 108...  Off  | 00000000:04:00.0 Off |                  N/A |
| 46%   69C    P2   237W / 250W |  10095MiB / 11173MiB |    100%      Default |
+-------------------------------+----------------------+----------------------+
|   1  GeForce GTX 108...  Off  | 00000000:81:00.0 Off |                  N/A |
| 68%   77C    P2   192W / 250W |   9197MiB / 11178MiB |    100%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      3922      G   /usr/lib/xorg/Xorg                           343MiB |
|    0      5369      G   /usr/bin/sddm-greeter                        197MiB |
|    0      7643      C   /opt/conda/bin/python                       9539MiB |
|    1      7644      C   /opt/conda/bin/python                       9183MiB |
+-----------------------------------------------------------------------------+
``
Most amazingly according to nvidia-smi I'm using about 500 watts between the two, all in about four vertical inches (thanks again for that genius motherboard layout, Supermicro)... I had to take the side panel off and rig up a box fan. Again, 1995 all over... (Spoiler alert: I put her on a Wemo insight integrated to my Home Assistant instance so I could track costs with kWh). Total system power draw from the outlet: 700 watts.

Stay tuned for updates with training time, energy usage, and overall costs.

SPOLIER ALERT: Any business should just buy the hardware.