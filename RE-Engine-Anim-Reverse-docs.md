**声明**  
  
**本文档仅做学习交流使用，请于下载24小时内删除，**  
**资源均来源网络，任何风险请自行负责，自行承担。**  

# 文件说明

[fmt_RE_Motion_Rel.py](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS/blob/main/fmt_RE_Motion_Rel.py)  
Noesis 插件脚本，支持 RE Engine 全系列游戏的模型/贴图/动画导入导出。  
内置自动加载选项，无需再维护两个文件。

[RE_AnimTools_BulletS.ms](https://github.com/AniBullet/BsKeyTools/blob/dev/_BsKeyTools/Scripts/BsScriptHub/98_%E5%8A%A8%E4%BD%9C%E9%80%86%E5%90%91/RE_AnimTools_BulletS.ms)  
3dsMax 脚本，支持调用 Noesis 导入导出动画、批量转换 FBX、修复帧率等。

### 自动加载全部动画

| 方式 | 持久性 | 说明 |
|------|--------|------|
| Noesis 菜单 | 当前会话 | `Tools > RE Engine > Auto Load All Motions` 点击切换勾选 |
| 脚本配置 | 永久 | 在 `fmt_RE_Motion_Rel.py` 头部设置 `bAutoLoadMotions = True` |
| 命令行参数 | 单次调用 | Noesis 命令行传入 `-noprompt`（3dsMax 脚本已内置此选项） |
| 批处理模式 | 单次调用 | Noesis 命令行传入 `-b` |

### 支持游戏

Resident Evil 2/3/4/7/8/9 Remake、Devil May Cry 5、Monster Hunter Rise/Sunbreak/Wilds/Stories 3、Street Fighter 6、Dragon's Dogma 2、Dead Rising DR、ExoPrimal、Apollo Justice AAT、Pragmata

# 必要准备

1. **游戏资源**  
解包后的动画文件（motlist 格式）

2. **ree-pak-rs** — 解析资源文件，自带 list  
[ree-pak-rs Releases](https://github.com/eigeen/ree-pak-rs/releases)  
[ree-pak-gui](https://github.com/eigeen/ree-pak-gui)   

3. **Noesis**（推荐 x64 版本，避免内存不足）  
[Noesis 官网下载](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91)  

4. **Noesis 动画插件**（个人修改版）  
[fmt_RE_MESH-Noesis-Plugin-BulletS](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS)  

5. **Blender 模型插件**（不导模型可跳过，需 Blender 4.3+）  
[RE-Asset-Library](https://github.com/NSACloud/RE-Asset-Library)  
[RE-Mesh-Editor](https://github.com/NSACloud/RE-Mesh-Editor)  
[RE-Chain-Editor](https://github.com/NSACloud/RE-Chain-Editor)  

6. **3dsMax 脚本** — 导入查看 / 批量转换 FBX / 修复帧率  
[BsKeyTools](https://github.com/AniBullet/BsKeyTools)  
[RE_AnimTools_BulletS.ms](https://github.com/AniBullet/BsKeyTools/blob/dev/_BsKeyTools/Scripts/BsScriptHub/98_%E5%8A%A8%E4%BD%9C%E9%80%86%E5%90%91/RE_AnimTools_BulletS.ms)  

* 可能有用的链接  
[MHWilds Modding Tool Collection](https://github.com/dtlnor/MonsterHunterWildsModding/wiki/Tool-Collection)

***
# 简单步骤

## 数据
1. 打开 ree-pak-rs.exe，选择对应游戏的 list 进行解包

2. 将 `fmt_RE_Motion_Rel.py` 放到 Noesis 插件目录  
如: `D:\Program Files\noesis\plugins\python`  

## 动画
3. 在 3dsMax 中运行 RE_AnimTools_BulletS.ms 脚本，选择目标游戏  
4. 勾选「默认导入所有动画」则自动加载全部 clip，取消勾选则弹窗手动选择  
5. 添加动画文件或目录批量加载  
6. 如需修复帧率，使用面板最下方的修复工具（怪猎荒野专用，其他看情况拓展）  

## 模型
直接用 Blender 插件：  
[RE-Asset-Library](https://github.com/NSACloud/RE-Asset-Library)  
[RE-Mesh-Editor](https://github.com/NSACloud/RE-Mesh-Editor)  
[RE-Chain-Editor](https://github.com/NSACloud/RE-Chain-Editor)  
注意设置好 Assets 路径，可以带预览选择导出模型  

## 重定向
BsRetargetTools 暂时只支持 biped 骨架，但支持任意轴向。  
BsKeyTools 里面也有集成，叫做 FBX 转 CS  
