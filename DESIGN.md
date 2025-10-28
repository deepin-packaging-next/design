# Packaging Design

## Quick Start

以 bash 为例，目前 deepin 的 bash 版本为 `5.2.21-2.1`，而 Debian 的 bash 版本为 `5.3-1`。

```
*   d958c31 (tag: debian/5.3-1, origin/debian/latest, debian/latest) Import Debian changes 5.3-1
|\  
| * ecc4faa (tag: upstream/5.3, origin/upstream, upstream) Import Upstream version 5.3
* | a234bd8 (tag: debian/5.2.37-2) Import Debian changes 5.2.37-2
* | ce7f080 (tag: debian/5.2.37-1.1) Import Debian changes 5.2.37-1.1
* | ffc054d (tag: debian/5.2.37-1) Import Debian changes 5.2.37-1
|\| 
| * 0151735 (tag: upstream/5.2.37) Import Upstream version 5.2.37
* | a8c377b (tag: debian/5.2.32-1) Import Debian changes 5.2.32-1
|\| 
| * 6fdfc36 (tag: upstream/5.2.32) Import Upstream version 5.2.32
* | 2f1a55e (HEAD -> deepin/latest, tag: debian/5.2.21-2.1, origin/deepin/latest) Import Debian changes 5.2.21-2.1
* | 48025c8 (tag: debian/5.2.21-2) Import Debian changes 5.2.21-2
|/  
* 080add2 (tag: upstream/5.2.21) Import Upstream version 5.2.21
```

## gbp 参数

```
gbp import-dsc \
    --create-missing-branches \
    --debian-branch=deepin/latest \
    --debian-tag 'debian/%(version)s' \
    --no-sign-tags \
    --pristine-tar \
    --upstream-branch upstream \
    --upstream-tag 'upstream/%(version)s'
```

## 问题

1. `debian/testing`、`debian/experimental` 与 `debian/trixie` 等该如何表示？
2. 导入一个新版本后，如果要再导入旧版本该怎么导入？
3. OBS 支持
4. 曾经的 Git 历史如何导入
5. .github 目录
6. debian/deepin 目录
7. Maintainer 与 XSBC-Original-Maintainer

## References

ubuntu-dev-tools
git-ubuntu