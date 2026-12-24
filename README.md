# Hi, I'm Oktay

I build things at home, measure them and write down what happened, including what went wrong.

## What I work on

- **Four-card AI server:** four AMD MI50 with 32 GB each on a dual-Xeon board, moved from a flat server into a quiet Fractal case.
- **Local AI:** language models, speech recognition and speech output on my own machines.
- **AI assistants as a team:** several assistants plan, build and check each other's work. I set the goals, build the hardware, test and decide.
- **Home automation** with Home Assistant.
- **Car electronics:** a self-made app on an Android head unit that shows engine data.
- **3D printing:** fitting parts for computers.

## My machines

- **AI server:** Supermicro X10DRL-i, 2× Xeon E5-2699 v4 (88 threads), 512 GB ECC RAM, 4× AMD MI50 32 GB (128 GB together), RTX 3060 12 GB, 4× 8 TB in mirrored ZFS, 2× 2 TB NVMe, SATA SSDs with 512 GB (system) and 1 TB, Proxmox.
- **Workstation:** Ryzen 9 9950X3D, RTX 5090 32 GB, 64 GB DDR5-6000, 2× 2 TB NVMe, Windows and Ubuntu. Sleeps until it is needed.
- **Always-on server:** ARCTIC Senza without a single fan, Ryzen 7 5700G, 64 GB RAM. Runs Home Assistant and the small services.

## Learned the hard way

- Flat server coolers in a normal case: over 90 °C after about 45 seconds. Tower coolers: 54 and 70 °C at 30 % fan speed.
- At 25 % some fans stopped, and the board went to 100 %. A lower limit of 30 % solved it.
- Two CPUs: results varied by 11 to 27 %. Pinned to one CPU: 0.9 %.

## How I work

Much of the code and many measurements come from AI assistants. The ideas, the hardware, the testing and the final decisions are mine.
