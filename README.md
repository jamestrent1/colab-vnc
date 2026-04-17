# Colab VNC + Firefox + noVNC + FRP

This repository provides a Google Colab notebook that creates a Linux desktop with Firefox, publishes it through noVNC (web VNC), and exposes that noVNC endpoint through your FRP tunnel.

## Files

- `colab_vnc_firefox_novnc_frp.ipynb` — main Colab notebook to run setup/start steps.
- `README.md` — usage instructions.

## Prerequisites

Before running the notebook, prepare your own FRP server (`frps`) and know:

- `serverAddr` (IP/hostname)
- `serverPort` (default often `7000`)
- `auth.token` (if your FRP server uses token auth)
- The public entry method you want (`remotePort` for TCP, or domain/subdomain for HTTP/HTTPS mode)

## How to run

1. Open `colab_vnc_firefox_novnc_frp.ipynb` in Google Colab.
2. Run cells in order from top to bottom.
3. In **Cell 2**, set your VNC password (`VNC_PASSWORD`).
4. In **Cell 4**, FRP client is downloaded and `frpc.toml` is generated.
5. Edit FRP config values in `frpc.toml`:
   - `serverAddr = "YOUR_FRP_SERVER_IP_OR_HOST"`
   - `serverPort = 7000`
   - `auth.token = "YOUR_FRP_TOKEN"`
   - `localIP = "127.0.0.1"`
   - `localPort = 6080`
   - `remotePort = 16080` (change as needed)
6. Run **Cell 6** to start `frpc`.
7. Run **Cell 7** to verify services and listening ports.

## Accessing the desktop from browser

The notebook starts noVNC on local Colab port `6080` and FRP forwards that port to your FRP server.

- If using TCP proxy with `remotePort = 16080`, open:
  - `http://<YOUR_FRP_SERVER_IP_OR_HOST>:16080/vnc.html`
- Then connect through noVNC and enter the VNC password from Cell 2.

You should reach the Colab desktop (XFCE), where Firefox is installed and can be launched from the desktop menu.

## Notes

- Colab runtimes are ephemeral; rerun notebook after runtime reset.
- Keep FRP token and server details private.
- You can adjust resolution in the Xvfb start command (Cell 3), currently `1920x1080x24`.
