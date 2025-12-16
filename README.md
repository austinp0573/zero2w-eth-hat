# Quick setup of a Raspberry Zero 2w with a Waveshare Ethernet (non-POE) HAT
(though it is technically on the bottom side of the board)

[Link to Waveshare Ethernet/USB Hub Box HAT](https://www.waveshare.com/product/raspberry-pi/boards-kits/raspberry-pi-zero-2-w-cat/eth-usb-hub-box.htm)

[Product Wiki](https://www.waveshare.com/wiki/ETH/USB_HUB_HAT_(B))

## Get Zero 2w DietPi image
[DietPi Zero 2w image download link](https://dietpi.com/downloads/images/DietPi_RPi234-ARMv8-Trixie.img.xz)

## Get Raspberry-Pi-Imager 2.0 (though any imager would work)
[Raspberry-Pi-Imager 2.0 AppImage download link](https://downloads.raspberrypi.com/imager/imager_latest_amd64.AppImage)


- Make it executable
```bash
chmod +x imager_2.0.0_amd64.AppImage
```

- Run it
```bash
sudo ./imager_2.0.0_amd64.AppImage
```

- Flash the image onto the desired media

## Configure DietPi
- A few configurations

1. Go to the flashed image

2. Open up `dietpi.txt`

- Set the following:

    - `AUTO_SETUP_LOCALE=en_US.UTF-8`
    - `AUTO_SETUP_KEYBOARD_LAYOUT=us`
    - `AUTO_SETUP_TIMEZONE="America/Chicago"`
    - `AUTO_SETUP_NET_ETHERNET_ENABLED=1`
    - `AUTO_SETUP_NET_WIFI_COUNTRY_CODE=US`
    - `AUTO_SETUP_NET_USESTATIC=1`
    - `AUTO_SETUP_NET_STATIC_IP=192.168.1.189`
    - `AUTO_SETUP_NET_STATIC_MASK=255.255.255.0`
    - `AUTO_SETUP_NET_STATIC_GATEWAY=192.168.1.1`
    - `AUTO_SETUP_NET_STATIC_DNS=9.9.9.9 149.112.112.112`
    - `AUTO_SETUP_NET_HOSTNAME=<the hostname you want>`
    - `AUTO_SETUP_HEADLESS=1`
    - `AUTO_SETUP_APT_INSTALLS=zram-tools s-tui htop vim-nox libsensors-dev`
    - `AUTO_SETUP_SSH_SERVER_INDEX=-2`
    - `AUTO_SETUP_SSH_PUBKEY=ssh-ed25519 <ssh-public key>`

- Save the changes

- Properly eject the micro-SD

- Put it in the Zero 2w

- Plug in the power and ethernet

- Wait for a few minutes

## Login via SSH

- from another system login via SSH

```bash
ssh root@192.168.1.189
```

## Go through installation

- Follow the prompts

- Double check that you're running headless
    - `dietpi-config` -> `Display Options` -> `Resolution` -> Set to `Headless` (at the bottom)
    - if you weren't `Headless`, after the configuration change it will require a `Reboot`

## Edit ZRAM

- Check if ZRAM is active

```bash
root@zero1:~# zramctl
NAME       ALGORITHM DISKSIZE DATA COMPR TOTAL STREAMS MOUNTPOINT
/dev/zram0 lz4         231.8M   4K   63B   20K       4 [SWAP]
```

- ZRAM is active, but to optimize it

```bash
vim /etc/default/zramswap
```

- Change:
    - `ALGO=zstd`
    - `PERCENT=100`

- Save and exit.

```bash
:x
```

- Restart the service.

```bash
systemctl restart zramswap
```

## Install Stress and Change governor to Performance

```bash
apt install stress
```

```bash
dietpi-config
```

- `Performance Options` -> `Governor` -> Set to: `Performance`

```bash
reboot
```

## Temperature and Performance Benchmarking

The [case](https://www.amazon.com/Raspberry-iUniker-Aluminum-Passive-Adapter/dp/B09XK36QNB/ref=sr_1_2?crid=15G1KK1T5SG0N&dib=eyJ2IjoiMSJ9.OjiIAvsKeBgx99YFWRT_EpvMBZBoMTvJ8ZUrIrRbbuwjiK4QDjYLCp_vvWIvGYufaa12JQGjVC_3HN0ryPHNQFZ4cSjVW4aodxv2X7Q0ILaUDaiOes9yIfacy51MBEkK480v5bzZoIJhfkFiECqyDnt87rBBRuwu3c_WHWIt3v_7Tel7ETVuXbsqH5IfX-gnKxizGnmw-uD24vbCn7bSTN0dEjbFI9mGleXdaoGdaQ4.4147h0VI0G4K7fr7dXqMpUkc3NBCZkuWouc_TSPVlm0&dib_tag=se&keywords=zero+2+w+case&qid=1765845680&sprefix=zero+2+w+case%2Caps%2C136&sr=8-2) that I usually use with a Raspberry Pi Zero 2w:

- Idles at `32 °C` (sometimes lower)

- No heatsink at all it is `39 °C / 102 °F`

- Run s-tui and create a .csv file of the data

```bash
s-tui -c --csv-file before_heatsink.csv
```

**dietpi-config -> Performance Options -> Overclock -> Low -> Reboot**

```bash
s-tui -c --csv-file overclock_before_heatsink.csv
```

**dietpi-config -> Performance Options -> Overclock -> default -> Reboot**

## Apply the Heatsink

```bash
s-tui -c --csv-file heatsink.csv
```

**dietpi-config -> Performance Options -> Overclock -> default -> Reboot**

```bash
s-tui -c --csv-file overclock_heatsink.csv
```

---

# A Graph of the Outcome
![Benchmarking Comparison Graph](./rpi_thermal_benchmark.png)

## With and Without Heatsink
![Heatsink](./with-heatsink.jpg) ![No-heatsink](./NO-heatsink.jpg)

## Thoughts on the results

Wired connections are far superior to their wireless brethern for basically everything except convienence. Using a OTG-USB to Ethernet adapter however is not a very good solution. The Waveshare Ethernet HAT (that is in fact, not, Hardware On Top, but instead HAB) makes connecting the zero 2w with ethernet very simple, and was, prior to supply chain disruptions, quite reasonably priced. Unfortunately, using it, makes using one of the Raspberry Pi Zero 2w heatsinks that does a very good job of thermal management untennable. This was my attempt to see how effective a small copper heatsink right on the CPU would be. As you can see from the graph, it is an improvement, though that improvement is quite marginal. That said, even with a modest overclock, it still seems to do well enough. It is generally ill advised to utilize this sort of hardware for things that peg CPU to near 100% for long periods of time, so with that in mind, I'm pleased enough with the results. And will consider this setup "deployable".

&nbsp;

**466f724a616e6574**