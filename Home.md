Welcome to the raspberry-pi4-crowpi-L wiki!

[www.crowpi.cc](https://www.crowpi.cc/products/crowpi-l?variant=39768427364485)

[CrowPi L wiki link](https://www.elecrow.com/wiki/index.php?title=CrowPi-L)
  - [CrowPi-L](https://www.elecrow.com/wiki/crowpi-l.html)

[CrowPi L OS image](https://drive.google.com/drive/u/0/folders/1u1EyVPib3FPV2qPV3YaLd3Gy72UWipQ4)
  - [Image Burning Method](https://www.elecrow.com/wiki/Image_Burning_Method.html)
  - [PI imager](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/)


```
To install or run Raspberry Pi Imager on Red Hat Enterprise Linux 8 (RHEL 8), your dependency setup depends on whether you are using the AppImage (recommended), Snap, or compiling from source.

Option 1: Using the Official AppImage (Easiest — Minimal Dependencies)

The official Linux download from the [Raspberry Pi Documentation](https://www.google.com/goto?url=CAESdwHEIkXXUu7ssNdunKps6LwderIC6cJnPDCu_NK3c3Xn_It6tMbYyzniBN1iety7p9ThcSW97Trjz0ehlNV_op2qzBA6vcD9Zt1bKaa60c8q8yLvSyKQD7AMjnLKVmFjSns5xUt1wMoajO-T06caYIInoGfFpkhr) is a self-contained AppImage. On RHEL 8, you only need FUSE and basic X11/Wayland graphical libraries to execute it:
bash
sudo dnf install fuse fuse-libs libX[1](https://www.google.com/goto?url=CAESbQHEIkXXzavFriaa3oWII63D958Sg3PlOKZqYrZXo-6dPJ_r9QMka0OX5uYiPNsuJ0M8bVYsLhfgcADskdFV4EffkFN1C0z_bBgv1YCPwt_4VxZzkrtn_sMb7-NcyN1J6njYv-u-wK_JgoDHMYY)1 libXext libXrender libxcb
Use code with caution.
Make sure you also make the downloaded AppImage executable (chmod +x imager_*.AppImage) and run it with sudo so it has permission to write to block devices.

Option [2](https://www.google.com/goto?url=CAESdwHEIkXXUu7ssNdunKps6LwderIC6cJnPDCu_NK3c3Xn_It6tMbYyzniBN1iety7p9ThcSW97Trjz0ehlNV_op2qzBA6vcD9Zt1bKaa60c8q8yLvSyKQD7AMjnLKVmFjSns5xUt1wMoajO-T06caYIInoGfFpkhr): Installing via Snap (snapd)

If you prefer a managed package, you can install rpi-imager through the Snap Store, which bundles its own Qt and system libraries:
1. Enable EPEL and required RHEL 8 repositories:bash
sudo subscription-manager repos --enable codeready-builder-for-rhel-8-$(arch)-rpms
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
Use code with caution.
2. Install and enable snapd:bash
sudo dnf install snapd
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
Use code with caution.
3. Install Raspberry Pi Imager (log out and back in first, or wait a moment for snap paths to initialize):bash
sudo snap install rpi-imager
```
