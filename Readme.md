#Hello

# 1) Install WSL + the VS Code WSL extension

**In VS Code’s Terminal (PowerShell)**

```powershell
wsl --install
wsl --set-default-version 2
```

Reboot if asked, then finish Ubuntu’s first-run setup. Official docs for `wsl --install` and basics are here. ([Microsoft Learn][1])

**Install the “WSL” extension in VS Code**

* Extensions panel → search **“WSL”** (Microsoft) → Install.
  VS Code’s Remote-WSL docs: open folders and run `code .` from WSL. ([code.visualstudio.com][2])

---

# 2) Verify and start Ubuntu

**Check installed distros**

```powershell
wsl -l -v
```

If you see something like:

```
NAME              STATE     VERSION
* docker-desktop  Running   2
  Ubuntu          Stopped   2
```

…start Ubuntu and set it as default:

```powershell
wsl -d Ubuntu
wsl --set-default Ubuntu
```

(Use the exact name shown by `wsl -l -v`, e.g., `Ubuntu-22.04`.) ([Microsoft Learn][3])

---

# 3) Open your project in VS Code (WSL)

**From the Ubuntu terminal**

```bash
# recommended: keep code in Linux home for speed
mkdir -p ~/projects && cd ~/projects
# move/clone your project here if it lives on C:
# cp -r /mnt/c/Users/<You>/Desktop/myproj .
cd myproj

# launch VS Code attached to WSL
code .
```

Tip: keeping projects under `~/` (not `/mnt/c/...`) gives much better performance. ([Microsoft Learn][4])
You can also use VS Code’s Command Palette → **WSL: Connect to WSL** or **WSL: Reopen Folder in WSL**. ([code.visualstudio.com][2])

---

# 4) Use a WSL terminal in VS Code

In the WSL-attached VS Code window, open the terminal (**+** in the Terminal panel) and make sure it says something like **bash** and **WSL: Ubuntu** in the status bar. Anything you run here executes inside Ubuntu. ([code.visualstudio.com][2])

---

# 5) Python environment & dependencies (inside WSL)

**Run these in the VS Code terminal (WSL):**

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

---

## That’s it

You’re now developing in Linux (WSL2) with VS Code. Next steps: run your app’s usual commands (tests, dev server, training scripts) in that same WSL terminal window. If you later need GPU/CUDA in WSL, follow Microsoft/NVIDIA’s guides for the CUDA-enabled driver and WSL setup. ([Microsoft Learn][5])

[1]: https://learn.microsoft.com/en-us/windows/wsl/install?utm_source=chatgpt.com "How to install Linux on Windows with WSL"
[2]: https://code.visualstudio.com/docs/remote/wsl?utm_source=chatgpt.com "Developing in WSL"
[3]: https://learn.microsoft.com/en-us/windows/wsl/?utm_source=chatgpt.com "Windows Subsystem for Linux Documentation"
[4]: https://learn.microsoft.com/en-us/windows/wsl/setup/environment?utm_source=chatgpt.com "Set up a WSL development environment"
[5]: https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl?utm_source=chatgpt.com "Enable NVIDIA CUDA on WSL 2"
