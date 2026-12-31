<p align="center">
  <img src="media/Eigenode.png" width="92" alt="Eigenode">
</p>
<h1 align="center">Eigenode</h1>
<p align="center"><strong>SSH · Slurm · VASP</strong>　/　iPhone &amp; Android</p>

用手机通过 SSH 连接计算集群，提交 VASP 作业、查看 Slurm 队列，跟踪结构弛豫和电子自洽过程。也可以直接打开本机的 CIF 或 POSCAR，旋转晶胞、测量键长和键角。

| 平台 | 系统要求 | 下载 0.7.1 |
| :--- | :--- | :--- |
| iPhone | iOS 17 及以上 | [下载 IPA](https://github.com/Christanding/Eigenode-SSH-VASP/releases/download/v0.7.1/Eigenode-0.7.1.ipa) · 自行签名，免费账户每 7 天续签 |
| Android | Android 9 及以上 | [下载 APK](https://github.com/Christanding/Eigenode-SSH-VASP/releases/download/v0.7.1/Eigenode-0.7.1.apk) · 已签名 |

[版本说明](https://github.com/Christanding/Eigenode-SSH-VASP/releases/tag/v0.7.1)　·　[安装与连接](#安装与连接)　·　[反馈问题](https://github.com/Christanding/Eigenode-SSH-VASP/issues)

https://github.com/user-attachments/assets/c703a7a7-fb23-4289-b78b-cb90b077a4c9

## 从提交到收敛

**准备输入文件**　通过 SFTP 进入计算目录，点「＋」从模板新建 `INCAR`、`KPOINTS` 和提交脚本。可以先在手机上改参数、检查输入，再保存到计算集群。

**在当前目录提交**　从文件页打开终端，输入 `sbatch` 和一个空格，选中目录里的脚本，按回车提交。多个计算目录可以各开一个会话，分别命名。

**查任务去向**　在「任务」里看排队原因和运行时间。任务离开队列后，按名称、编号或工作目录搜索历史记录。默认显示最近 3 天，可在设置里改为 1 至 30 天。

**看弛豫过程**　打开 `OSZICAR`，对照总能和从 `OUTCAR` 读取的最大原子力。点选曲线上的任意离子步，下方就能看到这一步的电子自洽过程。

**比较结构**　把 `POSCAR` 和 `CONTCAR` 加到「结构」，切换查看弛豫前后的原子位置。双击原子聚焦，选两个原子测距离，选三个测键角。调整配色和视角后可导出 PNG。

## 安装与连接

- **iPhone**　下载 IPA，用签名工具签名并安装。用免费 Apple 账户签名时，[有效期为 7 天](https://developer.apple.com/help/account/basics/about-your-developer-account)。建议第 6 天续签。续签或更新时，沿用原签名团队和应用标识，直接覆盖安装。请保留原应用和数据，以便继续使用本机 SSH 密钥。
- **Android**　下载 APK，在手机的文件管理器里打开。已有旧版时选择「更新」。

### 首次连接计算集群

0.7.1 通过预设的 SSH 网关连接计算集群。登录前，请确认你的集群账号可通过该网关访问。

1. 在手机的「连接教程」里点「复制公钥」，将以 `ssh-ed25519` 开头的整行公钥传到电脑。
2. 在电脑上打开计算集群的账号管理页面，找到 SSH 公钥设置，填入设备名，粘贴公钥并保存。
3. 回到手机，在「超算用户名」中填写登录名里 `@` 前面的部分，点「公钥登录」。

每台设备单独生成密钥。换手机时，按上面的步骤登记新设备的公钥。

### 离线查看结构

在「结构」页点「＋」，从本机选择 `.cif`、`.vasp`、`POSCAR` 或 `CONTCAR`。本地文件无需登录即可查看。
