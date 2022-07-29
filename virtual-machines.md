## KVM/VFIO/QEMU setup

It is inevitable that I run into some issues that Linux cannot face, so I turn to deploying Virtual Machines. GGEZ.

I accomplish this through a few means, most notably the [PCI passthrough via OVMF.](https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF) From my understanding, what this means is that in essence, you can pass through a GPU to the VM in order to remove a majority of the graphical load from the CPU, making for what is near bare-metal performance. It isn't without its caveats, however it is a perfectly usable experience.

## Hardware setup

See insert hardware page here.

## Installations

### "fourdimensions" (Windows 10)
Codename "fourdimensions" is a GPU-passthrough VM primarily to perform operations such as running Windows-specific programs or games that would otherwise outright not run on Linux or have a poor/unusable experience on Linux. 

### No name (macOS)
This is a GPU-passthrough VM primarily to give me the macOS desktop experience. It does not have a name yet, as it is not even possible yet due to not having a specific GPU by a specific vendor.