---
title: 安装 LocalDevVPN
sidebar_position: 100
---


# 如何安装 LocalDevVPN

[LocalDevVPN](https://github.com/jkcoxson/LocalDevVPN) 可以使得设备可以和自己通信，可用于刷新/安装App/启用JIT。 不过你可能听说了，最近苹果把LocalDevVPN下架了。本教程将带你安装LocalDevVPN。

~~你可以直接使用 3uFPSync 方法进行安装，但我还是保留了 i4Tools 可作为一个选择。~~

## 前言

基于最近 [对FairPlay的研究](https://github.com/EthanArbuckle/fairplay-decrypt), 人们发现了一种可以利用公开凭证更改App所有者的方法，可以使得像LocalDevVPN这样被下架的App也可以像AppStore上的App一样正常安装。

<details>
<summary>方法 1: 3uFPSync (暂不可用) </summary>
:::warning
3uTools 关闭了他们的凭证同步服务器, 所以此方法目前不可用。
:::

## 方法 1: 3uFPSync

如果你对Python开发和命令行比较熟悉，我们建议你直接使用[3uFPSync (由Duy Tran开发)](https://github.com/khanhduytran0/3uFPSync)来安装LocalDevVPN到你的设备。

1. 克隆仓库
2. 安装依赖:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```
3. 把你的设备连接到你的 PC/Mac
4. 安装LocalDevVPN:
```bash
python run.py
```
然后 LocalDevVPN 应该就已经安装到你的设备上了。

</details>

## 方法 2: 爱思助手
1. 在你的设备上打开此教程，然后点击下面的按钮来在你的设备安装 LocalDevVPN ipa (爱思助手凭证) 。
    <p>
    <a href="itms-services://?action=download-manifest&url=https://github.com/LiveContainer/livecontainer.github.io/releases/download/ldvpn/LocalDevVPN_i4.plist" target="_blank"><img src="https://github.com/CelloSerenity/altdirect/blob/main/assets/png/Download_Blue.png?raw=true" alt="Download .ipa" width="200" /></a>
    </p>
    可能要稍等一会安装确认提示才会出来
2. 尝试打开 LocalDevVPN。
3. 如果 LocalDevVPN 成功打开，那恭喜你，你可以关闭这个教程了。否则的话请继续。
4. [安装爱思助手](https://i4.cn/)，并根据其指引安装所需的驱动。
5. 把你的设备连接到你的 PC/Mac
6. 点击 "安装移动端" 来安装其商店 App 到你的设备
    <p class="img-scroll">
    <img src="/img/install-ldvpn/1.jpg" />
    </p>
7. 检查其商店 App 是否已经安装到你的设备。
8. 尝试再次打开 LocalDevVPN
9. LocalDevVPN 应该可以正常启动。你之后可以卸载其商店App以及爱思助手。