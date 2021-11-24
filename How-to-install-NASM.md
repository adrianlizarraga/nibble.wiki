**Follow these instructions at your own risk.**

# Windows 64-bit
### Install NASM
- Download the [NASM windows installer](https://www.nasm.us/pub/nasm/releasebuilds/2.15.05/win64/nasm-2.15.05-installer-x64.exe).
- Right-click the installer and select `Run as an administrator`.
- Follow the prompts to install NASM on your PC. Take note of the installation directory, which you'll need for the next steps.
### Add NASM to the system PATH
- Search and select `View advanced system settings` in the Windows start menu.
- Click on `Environment variables`. A new window should open.
- Click on the `PATH` entry under the `User variables for <user>` section.
- Click on the `Edit` button under the `User variables for <user>` section. A new window should open.
- Click on the `Browse` button and use the file explorer to browse to (and select) the directory containing the NASM executable (Ex: `C:\Program Files\NASM`).
- Click `Ok` to exit out of every window.
# Linux 64-bit
### Install NASM on Debian-based distros (Debian, Ubuntu, PopOS, etc.)
`sudo apt install nasm`
### Install NASM on Arch-based distros (Archlinux, Manjaro, Garuda, etc.)
`sudo pacman -S nasm`
### Install on other distros
You're on your own here. You'll probably need to google instructions for your package manager or [install from source](https://www.nasm.us/pub/nasm/releasebuilds/2.15.05/).
### Add NASM to PATH
If you installed NASM via your OS's package manager (e.g., `apt`, `pacman`, etc.), `nasm` should automatically be in your path. To check, run `nasm --version` in your terminal, and ensure the output is reasonable.

If you installed NASM from source, then you'll have to add the installation directory to your PATH environment variable. This process depends on your shell. For example, on Bash, you can add the following line to the end of your `~/.bash_profile` file: `export PATH="${PATH}:/<path_to_nasm>`.

The [arch wiki page on environment variables](https://wiki.archlinux.org/title/environment_variables) typically has advice that can applied to various Linux distributions.