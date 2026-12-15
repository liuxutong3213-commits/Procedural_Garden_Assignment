# Procedural Garden 10｜Windows Unreal 交接

## 当前目标

把 Linux Houdini 制作的园林场景导入 Windows Unreal。沿用 Windows 上现有 UE 工程的版本，原计划是 5.7 或 5.8。采用静态 FBX，在关卡里可以分别选中和移动左右廊道、桥体、屋顶、亭子和池塘。曲线控制已退出本次交付范围。这个 FBX 流程可以在没有 Houdini Engine 的 UE 工程里进行。

## 取得交付文件

- GitHub 仓库为 [Procedural_Garden_Assignment](https://github.com/liuxutong3213-commits/Procedural_Garden_Assignment)。历史提交 `ba476a2` 中确认有 `PCG_Assignment_09.hipnc` 和 `Garden_UE_09.hdanc`。它们对应早期 HDA 流程。
- 这次使用从 `PCG_Assignment_10.hipnc` 第 1001 帧导出的 FBX。Linux 上传目录是 `/home/s5810272/00_My_PCG/GitHub_Upload_10`。把三个分卷和本交接文档放进同一个 GitHub 目录。远端是否已有这三个分卷需在另一台电脑上查看。
- 三个分卷分别叫 `Procedural_Garden_10_UE_FBX.zip.001`、`Procedural_Garden_10_UE_FBX.zip.002` 和 `Procedural_Garden_10_UE_FBX.zip.003`。下载后放在同一个 Windows 文件夹。

在该文件夹打开 Windows 命令提示符（CMD），执行下面这行。若正在用 PowerShell，在终端里先输入 `cmd`。

```cmd
copy /b Procedural_Garden_10_UE_FBX.zip.001+Procedural_Garden_10_UE_FBX.zip.002+Procedural_Garden_10_UE_FBX.zip.003 Procedural_Garden_10_UE_FBX.zip
```

合并后的 ZIP 已在 Linux 上逐字节比对原包，并通过解压测试。完整 ZIP 的 SHA-256 为 `ecac621ba5f3f1e1ce0b0a248c5b5295f9e1b97576bbe2b8242787ca1e34637a`。在 Windows 上可用 `certutil -hashfile Procedural_Garden_10_UE_FBX.zip SHA256` 核对。解压后，`Procedural_Garden_10.fbx` 和 `Textures` 应在同一目录，包内的 `README.md` 是导入说明。

## Unreal 导入与验收

1. 在 UE 里用 **File → Import Into Level**，选择独立 Actors，导入为静态网格。通过 Content Browser 导入时关闭 **Combine Meshes**。FBX 已按厘米导出，首次用 1.0 比例，导入 FBX 法线并让 UE 按 UV0 计算切线。
2. 核对六个网格的摆放和独立可选状态。它们叫 `Corridor_01`、`Corridor_02`、`Pavilion`、`Bridge`、`Roof` 和 `Pond`。本地检查确认 FBX 包含六个网格、19 个材质槽、15 个贴图引用，贴图引用均为相对路径。
3. 五个建筑网格各用一套图集。每套贴图都以 `T_<网格名>_` 开头，同一个网格的各材质槽共用这一套图集。图集使用 **UV0**，五个建筑网格的原始 UV 在 **UV1**。底色和粗糙度从原 Houdini MaterialX 烘焙，法线图含对程序材质微表面凹凸的近似。

| 文件名后缀 | UE 材质输入 | 纹理设置 |
| --- | --- | --- |
| `BaseColor` | Base Color | 开启 sRGB |
| `Roughness` | Roughness | 关闭 sRGB |
| `Normal` | Normal | Normalmap 压缩，已按 UE 的绿通道向下约定输出 |

检查 UE 自动生成的材质连接，尤其是 `Roughness`。若它未自动连接，就把对应贴图接到 Roughness 输入。`Pond` 保留第 1001 帧的波浪几何，带蓝绿色基础材质 `M_Pond_Water`。如果需要更完整的水面光学效果，可在 UE 用项目水材质替换它。

**当前验证范围**是 Linux 上的导出文件、贴图引用及分卷恢复。Windows UE 的实际导入、场景比例和材质外观仍待验收。

## 给新 Codex 会话

在 Windows 上用 Codex 打开 UE 项目的本地文件夹。把解压后的 FBX 和贴图放在 Codex 能读取的位置，并将本文件附到新会话。如果这台电脑上的 Codex 已能访问对应 GitHub 仓库，也可以直接提供仓库目录。可以把这段话发给它：

> 请先读 CODEX_HANDOFF.md，接手 Procedural Garden 10 的 Windows UE 导入。请检查本机 UE 项目版本、三个分卷和解压后的 FBX/Textures。如果可以操作项目，请在测试关卡里导入第 1001 帧的静态 FBX，保留六个独立网格的布局。确认 19 个材质槽与五套 UV0 图集，并检查 Base Color、Roughness 和 Normal 的连接。请记录实际导入结果和需要我在 UE 编辑器里处理的地方。
