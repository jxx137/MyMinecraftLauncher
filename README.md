# MyMinecraftLauncher (Personal Build)

A personal, non-commercial desktop Minecraft launcher for **Windows**, built on top of the
open-source PCL2 (Plain Craft Launcher 2) codebase.

This repository exists to document the project and to serve as the associated project page for a
Minecraft Services **AppID review** request. It is a **personal hobby project**, not a product.

---

## What it is

- A local launcher I use on my own computer to start Minecraft: Java Edition with my own Microsoft account.
- A learning project: I am studying VB.NET / .NET Framework 4.8 desktop development by modifying an
  open-source launcher and adding features I personally want.

## What it is NOT

- **It does not distribute Minecraft, game files, or any Mojang/Microsoft assets.**
- **It does not bypass ownership checks.** A user must already own Minecraft: Java Edition on their
  own Microsoft account. The launcher only performs the standard OAuth 2.0 → Xbox Live → XSTS →
  Minecraft Services login flow on behalf of that user.
- **It is not published, sold, monetized, or offered as a download service.** No binaries are
  distributed from this repository.
- It is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.

## Why a Microsoft AppID is needed

The launcher signs in with a user's own Microsoft account through the standard public-client flow:

1. Microsoft OAuth 2.0 (device code / native client)
2. Xbox Live user authentication
3. XSTS authorization (`rp://api.minecraftservices.com/`)
4. `POST https://api.minecraftservices.com/authentication/login_with_xbox`

Step 4 returns `403 Invalid app registration` for any Azure application that has not been approved,
which is exactly what this review request is for.

## Features (personal build)

- Custom splash screen and theme color
- A dedicated "Bedrock Edition" page that detects the installed Microsoft Store build and can launch
  it through the `shell:AppsFolder` protocol
- Restored download page for the versions the user is entitled to
- CurseForge integration (API key not distributed)

## Credits and license

Based on **Plain Craft Launcher 2 (PCL2)** by 龙腾猫跃 (Meloong-Git):
https://github.com/Meloong-Git/PCL

The upstream project is distributed under the *PCL 分发有限许可*. All upstream notices, the license
file, and the original credits are retained in this repository. No binaries are redistributed; only
personal source modifications are documented.

**Please buy Minecraft if you want to play it:**
https://www.minecraft.net/store/minecraft-java-bedrock-edition-pc

## Contact

Contact details are provided in the AppID review submission form.

---

# 中文说明（简版）

这是一个**个人自用、非商业**的 Windows 版 Minecraft 启动器，基于开源项目 PCL2 的源码修改而成。

- 只用于在自己的电脑上，用**自己的微软账号**登录启动**自己已购买**的 Minecraft: Java Edition
- **不分发游戏本体或任何官方素材**，不绕过正版验证，不出售、不收费、不提供下载
- 与 Mojang / Microsoft 无任何隶属或授权关系
- 本仓库仅用于记录项目并作为 AppID 审批的关联项目页，**不发布任何可执行文件**

源码归属与许可遵循上游 PCL2 的《PCL 分发有限许可》，原始版权与署名全部保留。
