### `PHALA WARNING`

1. 由于测试过程涉及到 **抹除全盘数据** ，我们强烈建议您用一台 **备用闲置电脑** 参与我们的测试。 
2. 不推荐在 **只有一台电脑的情况下** 参与此次测试。 在此次测试后，您的电脑将被 **替换为linux系统。** 如果您测试完以后仍然要使用电脑做其他工作，我们强烈建议您 **提前备份好数据、准备好windows安装盘** 。 
3. 各种 **虚拟机** 平台无法参加，包括VirtualBox、VM Ware等等。各种 **VPS平台** 无法参加，例如阿里云、腾讯云、AWS的VPS服务器。但各种云平台的某些整组主机可以参加。 

本次测试活动仅限在您已阅读并同意以上风险提示的前提下参加，Phala将不承担因为个人操作不当导致的任何硬件或软件损坏、数据丢失之责任。 

### `参与矿力觉醒悬赏`

1. 只要您的设备**不在**[《Phala矿力觉醒硬件表》](https://shimo.im/sheets/3D3vHyGCRgDGWHGg/MODOC/)内，则可以领取**100PHA**的奖励。此悬赏长期有效 :)
2. 凭通过测试的截图或照片，即可找 [![](https://img.shields.io/badge/Join-%E5%BE%AE%E4%BF%A1%E7%BE%A4-brightgreen)](https://mp.weixin.qq.com/s/ck-yyS1y6TVlkAmLgcaxBg) 内 **@发哥** 领奖。

> 如何查看主板型号： [https://jingyan.baidu.com/article/4ae03de3b6c7253eff9e6be3.html](https://jingyan.baidu.com/article/4ae03de3b6c7253eff9e6be3.html) <br>
> 技术力高的小伙伴可自行尝试分区方案。


### 视频教程

- **第〇集：** [https://www.bilibili.com/video/av96117746](https://www.bilibili.com/video/av96117746)
- **第一集：** [https://www.bilibili.com/video/av95039223](https://www.bilibili.com/video/av95039223)
- **第二集：** [https://www.bilibili.com/video/av95167940](https://www.bilibili.com/video/av95167940)
- **第三集：** [https://www.bilibili.com/video/av95171535](https://www.bilibili.com/video/av95171535)

### 大体流程

1. 准备Ubuntu安装盘
2. BIOS设置
3. 安装Ubuntu
4. 下载测试包并解压
5. 运行测试

顺利的话全程不到30分钟即可完成。 


## 事前准备： 

1. **所需物品：** 一台闲置windows电脑，一个大于8G的U盘 
2. **数据备份：** 在云盘或硬盘上备份好这台电脑的所有数据 
3. **一个Windows安装盘：** 用于在测试完后恢复您的Windows系统。如果您不知道怎么制作Windows安装盘，可以在测试通过后前往售后服务点进行刷机。 
4. **下载Ubuntu：**  [http://mirrors.aliyun.com/ubuntu-releases/18.04/ubuntu-18.04.4-desktop-amd64.iso](http://mirrors.aliyun.com/ubuntu-releases/18.04/ubuntu-18.04.4-desktop-amd64.iso)（大约2G） 
5. **百度查询如何进入自己电脑BIOS设置和启动选项设置** （每个品牌不一样，比如小米电脑是F2和F12，另有一些是Del键）。 
6. **下载Rufus** ，Rufus是一个开源的Ubuntu镜像烧写软件。推荐直接官网 [下载3.9版本](https://github.com/pbatard/rufus/releases/download/v3.9/rufus-3.9p.exe)
   ## 

## 第1步：制作安装盘 

首先打开刚刚下载的rufus，没有安装，直接启动，

下面请按照以下步骤一一选择： 

**设备：** 选择你的U盘（切记不要选错，如果选了其他盘如C盘D盘会导致此盘数据丢失，建议只插1个U盘或移动硬盘） 

**引导类型选择** 那里不用点，点后面的 **选择** ，选你刚刚下好的ubuntu ISO镜像文件 

**分区类型** MBR或UEFI，灰色的就不管它 

**目标系统类型** 一定要选择带有UEFI的选项，灰色的就不管它 

**文件系统** 选择FAT32，灰色的就不管它 

点一下 **显示高级格式化选项** ，勾选 **快速格式化** 

最后，点击 **开始** 即可 

## 第2步：主板BIOS设置 


1. 重启电脑，狂按刚刚查到的键。进入BIOS设置后，需使用上下左右方向键操控。Enter为确认。 
2. 在一级菜单里找到 **Security（安全选项）** ，再找到 **Secure Boot（安全启动）** ，按回车，出现选择菜单，选择 **Disabled（关闭）** 
3. 回到一级菜单，找到 **Boot（启动选项）** ，在 **Boot Mode(启动模式)里找到UEFI** 选项，选择启用。 
4. 按 **“F10”** 保存退出。 
5. 这时候如果自动开机，进入Windows。开好机以后选择 **重启** 。 
6. 重启的时候马上按进入启动选项的键，进入启动顺序选择，选择 **Linpus Lite** 。这时候电脑会顺利启动进入Ubuntu。 

## 第3步：安装 Ubuntu 


1. 等待一会，弹出一个黑色页面，选择 **Install ubuntu** 后回车； 
2. 我们推荐使用英文系统，因此在语言里选择English（中文可能会有bug）。之后跟着教学视频走就可以了 
3. 如果还有不懂的， [可以参考这个视频](https://www.bilibili.com/video/av49033930?from=search&seid=10820524667669482113)

## 第4步：下载 Phala测试包 

1. 打开桌面上的firefox火狐浏览器，在网址栏输入： [http://files.phala.network/phala-test.zip](http://files.phala.network/phala-test.zip)
2. 将下载好的文件解压到桌面。 

## 第5步：运行测试 

1. 打开刚刚解压的文件夹 
2. 在文件夹空白处右键，选择 **Open in terminal（在终端打开）** 

![图片](https://uploader.shimo.im/f/Fm2kP12h7ZsZlwcZ.png!thumbnail)

3. 在终端里输入： **sudo ./phala-sgx-init.sh** 
4. 输入你自己设置的密码（输入时光标不会移动） 
5. 等程序自动运行，如果跟下图一样那就是运行成功 

![图片](https://uploader.shimo.im/f/qe1kGpjcTm8n8W8U.png!thumbnail)

6. **输入sudo reboot，回车，等待重启。** 
7. 重启后，再打开刚刚那个文件、空白处右键、选择Open in terminal（在终端打开） 
8. 输入 **sudo ./phala-test.sh** ，回车。 
9. 输入自己的密码。 
10. 等程序自动运行。 

## 第6步，检测结果 

如果通过测试，显示如以下信息： 

![图片](https://uploader.shimo.im/f/mQbqohyU32oBfZPd.png!thumbnail)


* **恭喜你的电脑通过了测试！** 
* 若出现红色的  **SGX HW TEST FAILED！** 则说明计算机 **不具备SGX功能，无法参与 Phala 挖矿 :(** 
* 若出现红色的 **SGX Driver is NOT Readly** 但有绿色的SGX HW TEST SUCCESSED！则可能是驱动安装有问题或者BIOS版本问题 
  * 如有可能请联系你的主板生产厂家，寻求帮助 
* 若出现红色的 **Phala.Network TestAPP is Crash!** 且前两行均为绿色则可能是主板BIOS支持问题或者系统安装问题 
* 若出现红色的 **Test FAILED** 且前三行均为绿色则有可能是BIOS版本过低或者链接Intel服务器失败（一般外国网站链接问题），建议再次输入 **sudo ./phala-test.sh** 。如果输入5-6次后仍然是这个结果，请咨询群内项目方人员。 

## 第7步，把通过测试的照片返回客服即可 

<br>

## FAQ 

### 如何查看我的电脑是否支持SGX？ 

我们为您整理了一个 [CPU清单](https://github.com/Phala-community/Phala-wiki-draft-CN/wiki/%E6%94%AF%E6%8C%81-SGX-%E7%9A%84-CPU-%E5%88%97%E8%A1%A8)  ，如果您的设备使用的CPU在清单内，那么就可以参与此次活动。拿不准的可以问客服。 

### 怎么查看自己电脑的芯片？ 

【桌面】——【我的电脑】——右键——【属性】 

### Mac电脑可以参与吗？ 

暂不支持Mac电脑挖矿。感谢支持。 

### 我只有一台电脑，不想抹全盘，怎么办？ 

**我们强烈建议您使用抹全盘的安装方式。** 

**分区方式较为复杂，且风险较大。** 

Phala挖矿程序运行时，这台电脑也无法做别的工作。 

因此建议您使用备用电脑参与我们的测试。 

如果您没有备用电脑，可以以后考虑直接购买我们的矿机参与挖矿。 

### 为什么我在启动选项里看不到windows以外的盘？ 

把U盘格式化为FAT32格式，然后重新用软件写入，再测试。 

若一直不行，可能你需要换个U盘了。 

### 为什么我在终端里输入指令后明明正确的密码一直说我不对？ 

在Ubuntu终端里输入密码时，密码不会像平常一样显示为******，光标也不会移动，而是在隐藏的状态下输入的。虽然没有显示，但直接输入就是有效的。 

此外也请注意密码的大小写。 

<br>
<br>
<br>

**Phala团队**  <br>
**衷心感谢您的参与和支持** 
