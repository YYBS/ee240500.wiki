Topics
how to recompile the kernel and how to do root filesystem modification

Introduction
1.Root filesystem 是構成 filesystem 的最小集合，它包含所有 Linux 開機時需要的檔案及資料夾，如 initrd 、init.d裡的各項服務，、/etc、/proc、/lib等，而且位置全都是從根目錄（ / ）開始，它可以算是整個 filesystem 的源頭。在嵌入式系統中， root filesystem 通常包含了能滿足各種基本使用的工具，如 ls 、 mount 等，之後如果需要額外的儲存空間或檔案則是再透過 mount 來把其他的儲存裝置掛載進來。
2.OpenCV的全稱是Open Source Computer Vision Library，是一個跨平台的電腦視覺庫。
3.

Related parts of our lab
For the topic, write an explanation about how or why we use related technology in the lab.

Questions about the topic or our lab
1.第三代擴充功能檔案系統（英語：Third extended filesystem，縮寫為ext3）<===不太懂這東西


You can check this website for an example of a preview report.