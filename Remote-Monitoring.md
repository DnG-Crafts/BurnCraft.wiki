# Remote Monitoring

Watch a job from your phone, tablet or another computer on the same network - and pause or stop it if something goes wrong.

## Turn it on

1. Open **Settings** (gear icon) → **Remote monitoring**.
2. Tick **Show jobs on a web page for phones and other computers on this network**.
3. Note the address shown (for example `http://192.168.1.20:8787`) and the **PIN**. **New PIN** makes a new one; you can change the **port** if 8787 is in use.
4. On Windows, allow BurnCraft through the firewall **on private networks only** when asked.

It's **off by default**.

## The web page

Open the address in your phone's browser. It shows the machine, job progress, elapsed and remaining time, the head position, and the live camera picture (if the camera is running). The page vibrates and beeps when a job finishes.

**Pause**, **Resume** and **Stop** buttons control the job - these always need the PIN.

## Privacy

- **Require the PIN to view** - when on, the PIN is needed even to watch. When off, anyone on your network can see progress and the camera (but still can't control the laser without the PIN).
- The page only works on your local network; it isn't reachable from the internet unless you set up port forwarding on your router - don't.
