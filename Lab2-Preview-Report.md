# **Topics:**
**1.HOW to boot with Nitrogen6X or with SD card**

1. **introduction:**
U-boot 是 boot loader 的一種，boot loader 是一開始要啟動硬體到系統的一些準備
像是初始化CPU,存儲式系統。
kernel是核心，核心就是系統上面的一個檔案， 這個檔案包含了驅動主機各項硬體的偵測程式與驅動模組
rootfs 是跟記憶體配置有關，跟檔案系統有關，跟ramfs很像，可是比他更特別一點
boot loader利用 kernel 和 rootfs 來達到一開始system的啟動。

2. **Related parts of our lab:**
這次lab要讓我們認識到一般系統開機時，需要哪些東西的幫忙
我們要自己安裝核心和一些配件
認識U-boot(bootloader)的用法
