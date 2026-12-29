# DarkPulse Hunter

A Bash network-traffic analysis tool built on TShark. Hunter captures live HTTP traffic on the local network interface, and when you stop the capture it re-reads the capture file, exports the objects that were transferred over HTTP, SMB and FTP, and hunts for suspicious payload data — hashing anything it finds so it can be checked and documented.

## Features

- **Live capture** — records HTTP traffic (`tcp port 80`) on interface `eth0` with TShark, storing the source/destination IPs, HTTP host and requested URI.
- **One-key analysis** — pressing `Ctrl+C` stops the capture and automatically starts the analysis phase (via a signal trap).
- **Object export** — exports transferred objects from the capture for the `http`, `smb` and `ftp` protocols into an export folder.
- **Payload hunting** — scans the capture for long hexadecimal strings, decodes them back into data, and flags them as potentially malicious.
- **Hash reporting** — computes a SHA-256 hash for each suspicious payload (under 1 MB) and appends it, with a timestamp, to `Hash_output.txt` for later verification against threat-intelligence sources.
- **Self-installing** — installs TShark automatically if it is missing.

## Requirements

- A Debian-based Linux system (developed on Kali Linux)
- Root / sudo privileges (required for packet capture)
- `bash`, `apt-get`, `figlet`
- `tshark` (installed automatically by the script if missing)
- `xxd`, `sha256sum`, `ifconfig` (net-tools)

## Installation

```bash
git clone https://github.com/Evenchen21/DarkPulse-Hunter.git
cd DarkPulse-Hunter
chmod +x DarkPulse_Hunter.sh
```

## Usage

```bash
sudo ./DarkPulse_Hunter.sh
```

The script displays your local IP address and starts capturing. Let it run while the network activity you want to inspect takes place, then press `Ctrl+C` once to stop the capture and run the analysis. Results are stored on the Desktop:

- `Hunter_File` — the capture file
- `Hunter_Export` — objects exported from the capture
- `Hash_output.txt` — timestamped SHA-256 hashes of suspicious payloads

## How It Works

Hunter runs TShark in two passes. The first pass captures packets on `eth0` filtered to TCP port 80 and writes selected fields plus the raw capture to disk. A `SIGINT` trap (Ctrl+C) triggers the second pass: TShark re-opens the capture with display filters, exports embedded objects for HTTP/SMB/FTP, and the script scans the capture content for hex strings longer than 8 characters. Each candidate is decoded from hex, size-checked, hashed with SHA-256 and logged — giving the analyst a hash list that can be cross-referenced with malware databases.

## ⚠️ Legal & Ethical Use

This tool is intended **only** for authorized security testing, research and education, on systems and networks you own or have explicit written permission to test. Unauthorized use against systems you do not own may be illegal.

**כל הזכויות שמורות ל DarkPulse**
