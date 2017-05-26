## Server Debian 9
    Setting up console-setup (1.164) ...
    Processing triggers for initramfs-tools (0.130) ...
    update-initramfs: Generating /boot/initrd.img-4.9.0-3-amd64
    W: initramfs-tools configuration sets RESUME=UUID=7c1ef6e3-7bf7-4976-a7a1-d6cd49a6597c
    W: but no matching swap device is available.
    I: The initramfs will attempt to resume from /dev/sda3
    I: (UUID=9159c7e9-fdf2-45f3-8039-a8246e176226)
    I: Set the RESUME variable to override this.
    W: mdadm: /etc/mdadm/mdadm.conf defines no arrays.

Reference: https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=861057

I tried this:
    /etc/initramfs-tools/conf.d/resume

    #RESUME=UUID=7c1ef6e3-7bf7-4976-a7a1-d6cd49a6597c
    RESUME=UUID=9159c7e9-fdf2-45f3-8039-a8246e176226
