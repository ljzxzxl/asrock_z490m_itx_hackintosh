# asrock_z490m_itx_hackintosh

EFI for ASROCK Z490M ITX/AC with OpenCore bootloader (iMac20,2 / DW1560 Broadcom Wi-Fi + Bluetooth).

## 当前 EFI（顶层 `EFI/`）

顶层 `EFI/` 已与本机现行、实机验证的方案同步（2026-12-13），无线方案为
**SimpleBCM 1.2.1 RELEASE + 原生 Skywalk**，无需 OCLP / root patch：

- Wi-Fi：`SimpleBCM.kext` 驱动 DW1560 (`14e4:43b1`)，使用 macOS 原生
  `IOSkywalkFamily` / `IO80211Family`；旧的 `IOSkywalkFamily.kext` /
  `IO80211FamilyLegacy.kext` / `AirPortBrcmNIC.kext` 注入与 Skywalk Block 均已禁用。
- 蓝牙：`BrcmPatchRAM3` + `BrcmFirmwareData` + `BlueToolFixup`（与 WiFi 方案独立）。
- `csr-active-config=0xA03`、`AMFIPass.kext` 启用；`boot-args` 含
  `brcmfx-driver=2 brcmfx-country=#a`。
- OpenCore / 全部 kext / `config.plist` 与仓库 `asrock_z490m_efi` 的
  `feature/simplebcm` 分支逐字节一致（`ocvalidate` 通过）。

具体方案说明、验证记录、已知限制（含 Mac→iPhone 隔空投送单向为 DW1560 蓝牙侧
已知问题、v1.2.1 热点 bug 已修复）见 `asrock_z490m_efi` 仓库 README。

## 历史存档

以下目录为各时期的历史 EFI 变体，仅作存档、不再维护，本次未改动：

- `EFI_Beta/`、`EFI_Beta2/`、`EFI_Beta3/`
- `EFI_RC/`、`EFI_Lorys89/`
