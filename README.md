# ZWRT F7615UV3b 自动编译仓库

本仓库通过 GitHub Actions 拉取上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）最新源码，自动编译 **ZTE ZXHN F7615UV3b**（`zte_f7615uv3b`）固件。

## 触发编译
- 每次向 `main` 分支推送会自动触发编译；
- 也可在仓库 **Actions → Build ZWRT F7615UV3b → Run workflow** 手动触发编译最新源码。

## 产出文件
编译完成后可在 **Actions Artifacts** 或 **Releases** 下载：
- `*-zte_f7615uv3b-squashfs-sysupgrade.bin`（升级/刷机固件）
- `*-zte_f7615uv3b-initramfs.itb`（内存引导镜像）
- `SHA256SUMS.txt`
