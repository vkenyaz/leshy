
# Leshy

A simple declarative QEMU virtual machine launcher using dmenu. I made this
because virt-manager was too much for my purposes, I wanted something simple.

## How to use

In your .config, make a 'leshy' directory that follows this pattern:

```
/home/user/.config/leshy
├── disks           --- These are your actual disk images. (made with qemu-img)
│   ├── templeos.qcow2
│   └── zealos.img
└── vms             --- These are your configuration files for each VM.
    ├── TempleOS
    └── ZealOS
```

Configuration files are simple, they just specify the architecture and the QEMU
flags you would use otherwise:

```
ARCH="x86_64"
FLAGS="-boot menu=on -enable-kvm -audiodev sdl,id=snd0 -machine q35,pcspk-audiodev=snd0 -hda templeos.qcow2 -m 4G -smp 8
```


## INFO
Website: https://vilyaem.xyz

Support this project:

XMR:48Sxa8J6518gqp4WeGtQ4rLe6SctPrEnnCqm6v6ydjLwRPi9Uh9gvVuUsU2AEDw75meTHCNY8KfU6Txysom4Bn5qPKMJ75w
        
WOW:WW2L2yC6DMg7GArAH3nqXPA6UBoRogf64GodceqA32SeZQpx27xd6rqN82e36KE48a8SAMSoXDB5WawAgVEFKfkw1Q5KSGfX9
    
Liberapay: https://liberapay.com/vilyaem/donate

## "LICENSE"

Public Domain CC0
