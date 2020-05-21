mini ISO ＆ live CD on Docker
==================

Welcome to the mini_ISO wiki !

Directory
================

*   [概述](#overview)
    *   [為什麼定制 Live CD](#Why)
    *   [系統要求](#System)
    *   [安裝先決條件](#Install)
*   [獲取基本系統](#base)
    *   [提取 CD .ISO 內容](#ISO)
    *   [解壓縮桌面系統](#Desktop)
    *   [準備 chroot](#chroot)
*   [客制化](#Customization)
    *   [Apt](#Apt)
    *   [定制限制](#limits)
    *   [高級定制](#Advanced)
*   [清理](#Cleanup)

*   [製作CD映像](#image)
    *   [組裝文件系統](#filesystem)
    *   [刻錄映像](#Burning)
*   [參考文獻](#references)

<h2 id="overview">概述</h2>

<h3 id="Why">為什麼定制 Live CD</h3>

可能希望將 Ubuntu Desktop Live CD 定制為：

<li>製作自己的# Ubuntu發行版
<li>展示特定的應用程序
<li>本地化為某種語言
<li>刪除軟件包
<li>添加軟件包
<li>更新軟件包
<li>更改系統默認設置


<h3 id="System">系統要求</h3>

<li>至少3-5 GB的可用空間 </li>

<li>至少512 MB RAM和1 GB交換空間（推薦）</li>

<li>支持squashfs的Ubuntu內核（自Ubuntu 6.06起出現）</li>

<li>QEMU / KVM，VirtualBox 或 VMware進行測試（可選）</li>

<li>squashfs-tools，解壓縮並重新編譯“實時”文件系統 </li>

<li>genisoimage，以編譯新的ISO映像 </li>

<h3 id="Install">安裝先決條件</h3>



<h2 id="base">獲取基本系統</h2>

<h3 id="ISO">提取 CD .ISO 內容</h3>

<h3 id="Desktop">解壓縮桌面系統</h3>

<h3 id="chroot">準備 chroot</h3>



<h2 id="Customization">客制化</h2>

<h3 id="Apt">Apt</h3>

<h3 id="limits">定制限制</h3>

<h3 id="Advanced">高級定制</h3>



<h2 id="Cleanup">清理</h2>



<h2 id="image">製作CD映像</h2>

<h3 id="filesystem">組裝文件系統</h3>

<h3 id="Burning">刻錄映像</h3>



<h2 id="references">參考文獻</h2>

- https://help.ubuntu.com/community/LiveCDCustomization
