### 调研内存镜像文件
* Win10_x64_AES128-CBC.bin (Win10 Bitlocker兼容加密方式默认加密算法)
* Win10_x64_AES128-XTS.bin (Win10 Bitlocker新版本加密算法AES-XTS，默认128位)
* Win10_x64_AES256-XTS.bin (Win10 Bitlocker新版本加密算法AES-XTS，调整为256位)

以上内存镜像文件通过DumpIt工具获取，均为RAW格式的内存镜像

### 内核调试
通过VMWare + Windbg进行双击调试，断点参见[https://tribalchicken.net/recovering-bitlocker-keys-on-windows-8-1-and-10/](https://tribalchicken.net/recovering-bitlocker-keys-on-windows-8-1-and-10/)
得到FVEK所在的内存池，如下图：
![](https://github.com/cofarmer/volatility-bitlocker/blob/master/Dingtalk_20210407165548.jpg)
图中红色框中的数据为FVEK所在内存池起始位置，内存池tag为"None"，通过Windbg自带的pooltag.txt中查找得知，tag为None的内存池是ExAllocatePool函数申请的内存池

`None - <unknown>    - call to ExAllocatePool`

pooltag.txt文件位置：Windbg安装目录的\triage\pooltag.txt

内存池的首部为_POOL_HEADER结构体，池的大小通过结构体中的BlockSize计算出来。现代版本的操作系统中，池分配按照chunk大小(ChunkSize)对齐分配。32位系统的ChunkSize为8字节，64位系统中的ChunkSize为16字节。因此这里的内存池大小为0x50 * 0x10 = 0x500，十进制为1280，通过调研发现，新版本Windows10系统中，Bitlocker FVEK密钥分配的内存池大小在1280到1408之间。

Volatility可实现导出指定tag的内存池，命令如下：

`python vol.py -f d:\Win10_x64_AES128-XTS.bin --profile=Win10x64_18362 poolpeek -t None`

改命令会输出找到的tag为None的内存池虚拟机地址和内存池大小