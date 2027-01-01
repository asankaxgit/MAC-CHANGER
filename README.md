<div align="center">

# ðŸ•µï¸ macshift

### Spoof your network identity in one command.

A lightweight, no-nonsense Python tool to change the **MAC address** of any
network interface on Linux â€” for privacy, security testing, and lab work.

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Root-Required-red?style=for-the-badge&logo=gnubash&logoColor=white)
![Maintained](https://img.shields.io/badge/Maintained-Yes-success?style=for-the-badge)

![Stars](https://img.shields.io/github/stars/asankaxgit/macshift?style=flat-square&color=yellow)
![Forks](https://img.shields.io/github/forks/asankaxgit/macshift?style=flat-square&color=blue)
![Issues](https://img.shields.io/github/issues/asankaxgit/macshift?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/asankaxgit/macshift?style=flat-square)

</div>

---

```text
 __  __          _____    _____ _                                
|  \/  |   /\   / ____|  / ____| |                               
| \  / |  /  \ | |      | |    | |__   __ _ _ __   __ _  ___ _ __ 
| |\/| | / /\ \| |      | |    | '_ \ / _` | '_ \ / _` |/ _ \ '__|
| |  | |/ ____ \ |____  | |____| | | | (_| | | | | (_| |  __/ |   
|_|  |_/_/    \_\_____|  \_____|_| |_|\__,_|_| |_|\__, |\___|_|   
                                                  __/ |          
            e8:d0:fc:e8:3a:30   <==>   random    |___/           
```

## ðŸ“– Overview

Every network card ships with a hardware **MAC address** that identifies it on
a local network. `MAC-CHANGER` lets you temporarily replace that address with
one of your choosing â€” useful for protecting your privacy on public networks,
bypassing MAC-based filters on networks you own, and for penetration-testing
labs.

It wraps the classic `ifconfig` workflow in a clean command-line interface,
complete with an animated banner, argument validation, and a live readout of
your new network configuration.

## âœ¨ Features

| | Feature |
|:--:|:--|
| âš¡ | **One-command spoofing** â€” change any interface's MAC in seconds |
| ðŸŽ¨ | **Animated ASCII banner** with typed-out usage hints |
| ðŸ›¡ï¸ | **Input validation** â€” friendly errors for missing/invalid arguments |
| ðŸ” | **Instant verification** â€” prints the updated `ifconfig` output |
| ðŸª¶ | **Zero dependencies** â€” pure Python standard library |

## ðŸ§° Requirements

- ðŸ **Python 3.x**
- ðŸ§ **Linux** operating system
- ðŸ”‘ **Root privileges** (run with `sudo`)
- ðŸ› ï¸ **`ifconfig`** (`net-tools`) â€” available on most distros, or install via your package manager

## ðŸš€ Installation

```bash
# Clone the repository
git clone https://github.com/asankaxgit/macshift.git

# Enter the project directory
cd MAC-CHANGER
```

## âš™ï¸ Usage

```bash
sudo python mac_changer.py -i <interface> -m <new_mac_address>
```

**Example** â€” set `wlan0` to a custom address:

```bash
sudo python mac_changer.py -i wlan0 -m e8:d0:fc:e8:3a:30
```

### Options

| Flag | Long form | Description |
|:--|:--|:--|
| `-i` | `--interface` | Network interface to modify (e.g. `wlan0`, `eth0`) |
| `-m` | `--mac` | New MAC address in `XX:XX:XX:XX:XX:XX` format |
| | `--help` | Show usage information |

## ðŸ”„ How It Works

```text
1. Bring the interface down        ifconfig <iface> down
2. Assign the new hardware address  ifconfig <iface> hw ether <mac>
3. Bring the interface back up      ifconfig <iface> up
4. Print the refreshed config       ifconfig
```

## ðŸ“ Notes

- Some modern distributions use `ip` instead of `ifconfig`. If `ifconfig` is
  missing, install `net-tools` or adapt the script to use the `ip` command.
- Always double-check your MAC format (`XX:XX:XX:XX:XX:XX`) to avoid errors.
- MAC changes are **temporary** and reset on reboot.

## âš ï¸ Disclaimer

> This tool is intended for **privacy protection, education, and authorized
> security testing only**. Changing your MAC address may disrupt connectivity
> or violate network policies. Use it responsibly and **only on devices and
> networks you own or have explicit permission to modify**. The author assumes
> no liability for misuse.

## ðŸ“„ License

Â© 2025 **asankaxgit**. All Rights Reserved. See [`LICENSE`](LICENSE) for details.

<div align="center">

---

Made with ðŸ and a love for privacy Â· â­ Star the repo if it helped you!

</div>
