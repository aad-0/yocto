[README]
oe ==> openembedded
rk ==> rockchip

{meta-*}
rk: https://git.yoctoproject.org/meta-rockchip/about/
oe-core: git://git.openembedded.org/openembedded-core
oe: git://git.openembedded.org/meta-openembedded.git
arm: git://git.yoctoproject.org/meta-arm
poky: git://git.yoctoproject.org/poky


https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html
    This is the document that guides to build really basic yocto build.
    Note: This document shows how to build a yocto image for qemu
    You should read the mete-rk's git repo to findout how to build rock-x iamges
    My first worked-base images layers:
        layer                 path                                                     priority
        ========================================================================================================
        core                  {TOP_DIR}/poky/meta                                      5
        yocto                 {TOP_DIR}/poky/meta-poky                                 5
        yoctobsp              {TOP_DIR}/poky/meta-yocto-bsp                            5
        openembedded-layer    {TOP_DIR}/meta-openembedded/meta-oe                      5
        meta-python           {TOP_DIR}/meta-openembedded/meta-python                  5
        networking-layer      {TOP_DIR}/meta-openembedded/meta-networking              5
        arm-toolchain         {TOP_DIR}/meta-arm/meta-arm-toolchain                    5
        meta-arm              {TOP_DIR}/meta-arm/meta-arm                              5
        rockchip              {TOP_DIR}/meta-rockchip                                  1
        filesystems-layer     {TOP_DIR}/meta-openembedded/meta-filesystems             5
        meta-initramfs        {TOP_DIR}/meta-openembedded/meta-initramfs               5

https://github.com/radxa/meta-rockchip
    Another github repo. The repos in github.com are kindof old.
    I strongly advise to use the one under https://git.yoctoproject.org/meta-rockchip {meta-rk}
    yet, the meta-rk's about section is just about yocto and the progress of project.
    in this git repo's readme, how to write to an emmc/flash is mentioned.
