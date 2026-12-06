<div align="center">

# OpenThermal 红外热成像系统

![Version](https://img.shields.io/badge/Version-v4.0.8-2563eb?style=flat-square)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/Platform-macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-16a34a?style=flat-square&logo=creativecommons&logoColor=white)

<p>支持 Wi-Fi 无线连接与 USB Type-C 有线直连的红外热成像系统，可在浏览器、Windows / macOS / Linux 桌面端及 Android 移动端实时查看热成像画面与测温数据。</p>

<p>
  <a href="#hardware">已适配硬件</a> ·
  <a href="#files">仓库文件</a> ·
  <a href="#connect">连接方式</a> ·
  <a href="#access">访问设备</a> ·
  <a href="#features">主要功能</a> ·
  <a href="#firmware">固件升级</a> ·
  <a href="#faq">常见问题</a> ·
  <a href="#license">开源协议</a> ·
  <a href="#shop">官方店铺</a>
</p>

</div>

---

<div align="center">
<h2 id="hardware">🖥️ 已适配硬件</h2>

| 硬件型号 | 形态说明 |
| :---: | :---: |
| `INFRARED-MINI` | 无屏便携版 |
| `INFRARED-PRO` | 带屏手持版 |
| 更多硬件 | 适配中 |

<h2 id="files">📦 软件下载与仓库说明</h2>

<p>所有桌面端与移动端安装包均托管于 <strong><a href="https://github.com/lovelyterry/OpenThermal/releases/latest">GitHub Releases</a></strong>，仓库内仅保留说明文档与开源例程源码：</p>

| 项目 | 下载链接 / 路径 | 说明 |
| :---: | :--- | :--- |
| Windows 桌面端 | [`OpenThermal-x86_64.exe`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64.exe) / [`OpenThermal-arm64.exe`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64.exe) | x86_64 电脑使用 `x86_64`，ARM 芯片电脑使用 `arm64` |
| macOS 桌面端 | [`OpenThermal-arm64.dmg`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64.dmg) / [`OpenThermal-x86_64.dmg`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64.dmg) | M 系列芯片使用 `arm64`，Intel 芯片使用 `x86_64` |
| Linux 桌面端 | `.deb`: [`x86_64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64.deb) / [`arm64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64.deb)<br>`.rpm`: [`x86_64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64.rpm) / [`arm64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64.rpm)<br>单文件: [`x86_64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64) / [`arm64`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64) | Debian/Ubuntu 用 `.deb`，Fedora/RHEL 用 `.rpm`，其余可用单文件 |
| Android 客户端 | [`arm64-v8a.apk`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-arm64-v8a.apk) / [`armeabi-v7a.apk`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-armeabi-v7a.apk)<br>[`x86.apk`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86.apk) / [`x86_64.apk`](https://github.com/lovelyterry/OpenThermal/releases/latest/download/OpenThermal-x86_64.apk) | 64 位手机/平板推荐 `arm64-v8a`，32 位旧设备用 `armeabi-v7a` |
| iOS 端 | 无需下载安装包（或前往 [Releases](https://github.com/lovelyterry/OpenThermal/releases) 查看未签名 IPA 说明） | 不支持 USB 有线连接，请使用浏览器访问；未签名 IPA 需自行签名 |
| 开源例程目录 | [`source/`](./source) | 提供完整工程源码与 Python 上位机示例，详见 [`source/README.md`](./source/README.md) |

</div>

---

<div align="center">
<h2 id="connect">🔗 连接方式</h2>

<table>
  <thead>
    <tr>
      <th width="50%" align="center">无线连接</th>
      <th width="50%" align="center">有线连接</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="left">
        <ul>
          <li><strong>STA 模式</strong>：在【系统设置】→【无线局域网】中连接并保存目标 Wi-Fi，即可接入家庭或办公局域网；设备会自动记忆常用网络，下次优先连接信号最佳的网络。</li>
          <li><strong>AP 模式</strong>：设备上电后默认开启名为 <code>INFRARED-xxxxxx</code> 的无密码 Wi-Fi 热点，手机或电脑直连即可通信；可在【系统设置】中开关热点或修改名称与密码。</li>
        </ul>
      </td>
      <td valign="top" align="left">
        <ul>
          <li><strong>电脑端</strong>：使用 Type-C 数据线连接设备与电脑，打开桌面端客户端即可自动识别并显示画面。</li>
          <li><strong>手机端</strong>：Android 手机可通过 Type-C 数据线直接连接设备；iOS 设备不支持 USB 连接，请通过 Wi-Fi 连接后使用浏览器访问。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

</div>

---

<div align="center">
<h2 id="access">🌐 访问设备</h2>

<p>完成上述任意连接后，可通过网页端或客户端查看画面与控制设备：</p>

<h3>1. 网页端访问</h3>

| 访问方式 | 地址 | 适用说明 |
| :---: | :---: | :--- |
| **STA 模式** | 设备在局域网中的 IP 地址 | 接入路由器后由局域网分配 |
| **AP 模式** | `http://192.168.4.1` | 连接设备热点后的默认地址 |
| **域名访问** | `http://openthermal.local` | STA 与 AP 两种无线模式均支持 |

</div>

> [!NOTE]
> - **默认登录**：账号为 `admin`，密码为空，可在【系统设置】中修改。
> - **域名兼容**：若部分设备不支持 `.local` 域名解析，请直接使用上述 IP 地址访问。

<div align="center">

<h3>2. 客户端访问</h3>

| 连接方式 | 操作说明 |
| :---: | :--- |
| **自动发现** | 打开客户端软件后，客户端会自动搜索同一局域网内或通过 Type-C 直连的设备，点击即可连接。 |
| **手动连接** | 若自动搜索未发现设备，也支持手动输入设备 IP 地址进行连接。 |

</div>

---

<div align="center">
<h2 id="features">✨ 主要功能</h2>

| 功能模块 | 说明 |
| :---: | :--- |
| **图像调色板** | 提供多种插值平滑滤波算法与伪彩调色板，支持颜色反转、90°/180°/270° 旋转、水平/垂直镜像，以及最小温差跨度和百分位拉伸调节。 |
| **测温与显示** | 自动追踪最高温、最低温与定点温度并计算全画幅平均温度，三个光标均支持独立开关、样式切换与温度标签字号缩放；支持温度单位切换、发射率调节。 |
| **图像增强** | 支持 AI 画质增强、Gamma 曲线调节，可自由切换滤波器与伪彩方案。 |
| **数据统计** | 持久化记录温度、帧率与电池电压历史曲线，支持时间轴缩放、平移与数据导出。 |
| **截屏与录像** | 支持保存带测温标线的 PNG 截图与录制 MP4 视频。 |
| **传感器校准** | 用温度均匀的平整物体遮挡镜头，在【系统设置】中点击“传感器一致性校准”即可消除底噪。 |
| **视觉融合** | 如果设备拥有摄像头，可在客户端软件中开启**视觉融合**，将可见光画面与红外热成像实时同频融合，支持多种融合方式与参数调节。 |
| **RAW 录制** | 支持录制并保存原始红外测温数据 RAW。 |

</div>

> [!NOTE]
> **视觉融合**与 **RAW 录制**目前为实验性功能，需在设置页面手动开启。

<div align="center">

<h3>快捷手势</h3>

| 适用端 | 操作 | 功能 |
| :---: | :---: | :--- |
| **全端通用** | 上下滑动 | 切换伪彩调色板 |
| **全端通用** | 点击画面 | 移动定点测温位置 |
| **桌面端 / 移动端 / 网页端** | 左右滑动 | 切换插值滤波器 |
| **实体屏** | 左右滑动 | 切换侧边信息栏停靠在左侧或右侧 |
| **实体屏** | 长按屏幕 | 进入系统设置 |
| **实体屏** | 长按电源键 2 秒 | 开机或关机 |
| **实体屏** | 短按电源键 | 冻结或恢复画面，唤醒屏幕 |

</div>

---

<div align="center">
<h2 id="firmware">🔄 固件升级与 DIY 恢复</h2>

<p>内置 <code>infrared-mini</code>、<code>infrared-pro</code> 官方固件，固件烧录、全片擦除与设备密钥备份功能均已集成至客户端软件中，无需额外下载固件或使用独立工具：</p>

| 步骤 | 操作说明 |
| :---: | :--- |
| **1. 备份原厂密钥** | 使用 Type-C 数据线或 Android OTG 线连接设备与客户端，在客户端的“固件升级”页面检测到设备后点击**备份**，即可读取并保存密钥。 |
| **2. 刷写固件** | 选择 `infrared-mini` 或 `infrared-pro` 对应固件后点击**升级**，即可直接写入内置官方固件；如需清空芯片可使用**擦除**功能。 |
| **3. 恢复官方系统** | 填入或自动加载已备份的设备授权密钥后，选择对应产品型号执行**升级**，即可恢复出厂密钥。 |

</div>

---

<div align="center">
<h2 id="faq">❓ 常见问题</h2>

| 常见问题 | 解决方法 |
| :--- | :--- |
| **连上热点后 `http://openthermal.local` 打不开** | 部分手机或电脑不支持该局域网域名，请直接访问 `http://192.168.4.1`。 |
| **手机连上设备 Wi-Fi 后页面无响应** | 系统提示“当前 WLAN 无互联网连接”时请选择“保持连接”，并暂时关闭移动数据或“自动切换最佳网络”功能。 |
| **电脑无法识别 USB 串口** | 请先关闭其他可能占用串口的软件；若设备管理器仍未出现 COM 口，请检查数据线是否支持数据传输或安装对应 USB 串口驱动。 |
| **安卓手机 OTG 连接无反应** | 部分安卓手机默认关闭 OTG 供电，请在手机系统设置中手动开启 OTG 功能。 |
| **macOS 首次打开提示“无法验证开发者”** | 在【系统设置】→【隐私与安全性】中点击“仍要打开”即可。 |
| **Linux 串口提示权限不足** | 客户端会自动弹窗申请串口规则授权；若无法弹窗，可执行 `sudo usermod -aG dialout $USER` 后重新登录。 |
| **忘记登录密码** | 可使用客户端软件执行全片擦除后重新烧录固件，擦除前请先备份授权密钥。 |

</div>

---

<div align="center">
<h2>⚠️ 注意事项</h2>
</div>

> [!WARNING]
> - 严禁将镜头直接对准太阳、焊接电弧或高功率激光等强辐射源，否则会造成红外传感器永久损坏。
> - 镜头表面带有精密光学镀膜，勿用手指直接触碰或使用尖锐物擦拭，清洁时请使用气吹或专用镜头纸。
> - 测温距离与目标尺寸有关，被测目标在画面中占用的像素越多，测温越准确。

---

<div align="center">
<h2 id="license">📜 开源协议</h2>

<p>本项目采用 <strong><a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans">Creative Commons 署名—非商业性使用—相同方式共享 4.0 国际 (CC BY-NC-SA 4.0)</a></strong> 许可协议。</p>

<table>
  <thead>
    <tr>
      <th width="50%" align="center">您可以自由地</th>
      <th width="50%" align="center">惟须遵守下列条件</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="left">
        <ul>
          <li><strong>共享</strong> — 在任何媒介以任何形式复制、发行本作品</li>
          <li><strong>演绎</strong> — 修改、转换或以本作品为基础进行创作</li>
        </ul>
        <p>只要你遵守许可协议条款，许可人就无法收回你的这些权利。</p>
      </td>
      <td valign="top" align="left">
        <ul>
          <li><strong>署名</strong> — 您必须给出适当的署名，提供指向本许可协议的链接，同时标明是否（对原始作品）作了修改。您可以用任何合理的方式来署名，但是不得以任何方式暗示许可人为您或您的使用背书。</li>
          <li><strong>非商业性使用</strong> — 您不得将本作品用于商业目的。</li>
          <li><strong>相同方式共享</strong> — 如果您再混合、转换或者基于本作品进行创作，您必须基于与原先许可协议相同的许可协议分发您的贡献作品。</li>
          <li><strong>没有附加限制</strong> — 您不得适用法律术语或者技术措施从而限制其他人做许可协议允许的事情。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

</div>

---

<div align="center">
<h2>⚖️ 知识产权与专利声明</h2>

<p>本项目所涉及的相关核心技术与硬件方案<strong>已获得国家专利授权</strong>，受《中华人民共和国专利法》《著作权法》及相关国际条约保护。未经原作者书面许可，任何个人或组织不得擅自实施、抄袭、仿冒或将其用于商业活动；一经发现侵权行为，原作者将依法保留追究其法律责任及经济赔偿的权利。</p>

</div>

---

<div align="center">
<h2 id="shop">🛒 官方店铺</h2>

| 授权与服务说明 | 详细内容 |
| :---: | :--- |
| **一机一密钥** | 官方固件及配套软件不开源，以**一机一密钥**形式发放（已内置），购买密钥即视为已为该设备购买本软件终身订阅服务。 |
| **兼容授权** | 可使用与官方一致的硬件方案并直接运行官方固件与应用，仅需花费一杯咖啡钱购买一个密钥即可。大学生可凭 EDU 邮箱免费领取密钥一枚。 |

<p>如需购买硬件整机、外壳配件或定制模块，可前往官方淘宝店铺：</p>

<a href="https://shop237247974.taobao.com">
  <img src="https://img.shields.io/badge/官方淘宝店铺-点击前往-FF5000?style=for-the-badge&logo=taobao&logoColor=white" alt="官方淘宝店铺" />
</a>

</div>
