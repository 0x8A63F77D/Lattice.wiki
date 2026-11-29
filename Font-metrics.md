# 字体度量与 CI 字体环境

核实日期：2026-11-29。来源：Lattice PR #228 的 CI 字体清单（`font-manifests-<os>` 产物）。

用于 #206/#216 对齐契约（计划：仓库 `docs/superpowers/plans/2026-10-24-alignment-206-216.md`）。度量由 `FaceMetricsSource` 读取：Skia `SKFontMetrics`，Hinting=None、Subpixel=true、LinearMetrics=true，单位 DIP。A=ascent，D=descent，C=cap height，gap 在这些字体上为 0。

## 度量（11 / 12 / 13 px）

| 字体 | 平台 | A | D | C |
|---|---|---|---|---|
| Inter（内嵌） | 全部 | 10.656 / 11.625 / 12.594 | 2.656 / 2.898 / 3.139 | 8.000 / 8.727 / 9.455 |
| Segoe UI（Windows 默认） | Windows | 11.870 / 12.949 / 14.028 | 2.761 / 3.012 / 3.263 | 7.702 / 8.402 / 9.103 |
| Microsoft YaHei | Windows | 11.639 / 12.697 / 13.755 | 2.879 / 3.141 / 3.402 | 8.320 / 9.076 / 9.833 |
| Microsoft YaHei UI | Windows | 11.172 / 12.188 / 13.203 | 2.798 / 3.053 / 3.307 | 8.320 / 9.076 / 9.833 |
| Helvetica（macOS 默认） | macOS | 8.470 / 9.240 / 10.010 | 2.530 / 2.760 / 2.990 | 7.890 / 8.607 / 9.325 |
| PingFang SC | macOS | 11.660 / 12.720 / 13.780 | 3.740 / 4.080 / 4.420 | 9.460 / 10.320 / 11.180 |
| DejaVu Sans（Ubuntu 默认） | Linux | 10.210 / 11.139 / 12.067 | 2.594 / 2.830 / 3.066 | 8.016 / 8.750 / 9.484 |
| Noto Sans CJK SC | Linux（需安装） | 12.760 / 13.920 / 15.080 | 3.168 / 3.456 / 3.744 | 8.063 / 8.796 / 9.529 |

Noto Sans CJK SC 与 Noto Sans SC 的度量逐位相同（本机用官方 SubsetOTF 对照过），所以 Linux CI 用系统包即可，不需要提交字体文件。

## 运行时默认字体和 CJK 回退（未固定字体栈时）

- Windows：默认 Segoe UI。`运行中` 的回退：en-US → Yu Gothic UI，zh-CN → Microsoft YaHei UI。
- macOS：默认 Helvetica。回退 PingFang SC（en-US、zh-CN 一样）。
- Ubuntu：默认 DejaVu Sans。没有任何 CJK 字体，`运行中` 三个字全缺；CI 里用 apt 装 `fonts-noto-cjk` 后族名为 `Noto Sans CJK SC`。

## 决定

- 字体只由 CI 处理：仓库不提交字体文件，不用 submodule。Linux 在 `ci.yml` 里 `apt-get install fonts-noto-cjk` 后 `fc-cache -f`（owner 决定，2026-11-29）。

## 踩过的坑

- Avalonia 的 `SystemFontCollection.TryMatchCharacter` 先查已加载族缓存，再问平台。同一进程里先查 en-US 会把 Yu Gothic UI 写进缓存，随后的 zh-CN 查询拿到的也是它。每个（主字体, culture）探针要放在新进程里，独立检查用 `SKFontManager.MatchCharacter`。
- macOS 的系统 CJK 字体（PingFang）：`GlyphTypeface.PlatformTypeface.TryGetStream` 给出的流，`SKTypeface.FromData` 在 index 0 就返回 null。只能走 `SKFontManager.MatchFamily`，并且要求族名和字重、宽度、斜体完全相等才接受。
- macOS 的 `.AppleSystemUIFont`：Avalonia 报的族名是 `System Font`，流里的族名是 `.SF NS`，严格匹配对不上。它只是探针行，不作为闸门。
- `dotnet test` 的工作目录是测试 bin 目录，环境变量里的相对路径会让测试写出的文件到不了上传步骤，CI 里要用绝对路径。
- 镜像里已有的字体：Windows 有 YaHei 和 YaHei UI，Ubuntu 有 DejaVu Sans 和 Liberation Sans，macOS 有 PingFang SC（族在系统字体集合里）。Ubuntu 的 CJK 例外，要自己装。
