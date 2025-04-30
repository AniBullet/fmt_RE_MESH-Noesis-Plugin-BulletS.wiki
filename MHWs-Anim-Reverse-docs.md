**声明**  
  
**本文档仅做学习交流使用，请于下载24小时内删除，**  
**资源均来源网络，任何风险请自行负责，自行承担。**  

# 文件说明
[RE_AnimTools_BulletS.ms](https://github.com/AniBullet/MotionReverse/blob/main/ms/RE_AnimTools_BulletS.ms)   
3dsMax 脚本，用来导入导出动画  

[fmt_RE_Motion_OBT.py](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS/blob/main/fmt_RE_Motion_OBT.py)  
Noesis 脚本，OBT：Open Beta Test，指怪猎荒野公测版格式  
  
[fmt_RE_Motion_OBT_AutoLoad.py](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS/blob/main/fmt_RE_Motion_OBT_AutoLoad.py)  
同上，但是会自动加载所有动作，方便分离导出批量FBX  

[fmt_RE_Motion_Rel.py](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS/blob/main/fmt_RE_Motion_Rel.py)  
Noesis 脚本，Rel：Release，指怪猎荒野正式版格式  
（目前导入动画会丢失部分数据，待更新） 

[fmt_RE_Motion_Rel_AutoLoad.py](https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS/blob/main/fmt_RE_Motion_Rel_AutoLoad.py)  
同上，但是会自动加载所有动作，方便分离导出批量FBX 

  
# 必要准备
1.	Beta 游戏本体，因为正式版暂时没法完美导出正确动画  
（太大了，没法提供，网上搜一下，或者试试下面链接）  
https://dl.3dmgame.com/pc/141342.html  
单独Motion下载:   
https://www.alipan.com/s/CiQfCa5Sh8U  提取码: uk34  
  
2.	ree-pak-rs 解析资源文件，自带list  
https://github.com/eigeen/ree-pak-rs/releases  
  
3.	一个较高版本的 Blender（4.32或更高，不导模型可以不用）  
  
4.	Noesis（最好用x64 版本，否则可能内存会不足）  
https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91  
  
5.	导出动画的插件（Noesis用，个人自用修改版）   
https://github.com/AniBullet/fmt_RE_MESH-Noesis-Plugin-BulletS   
  
6.	导入导出模型插件（Blender用）  
https://github.com/NSACloud/RE-Asset-Library  
https://github.com/NSACloud/RE-Mesh-Editor  
https://github.com/NSACloud/RE-Chain-Editor   
  
7.	max 脚本，修复帧率问题，支持直接导入查看或者转换导出动画fbx  
https://github.com/AniBullet/MotionReverse/blob/main/ms/RE_AnimTools_BulletS.ms    
   


* 可能有用的链接  
https://github.com/dtlnor/MonsterHunterWildsModding/wiki/Tool-Collection

***
# 简单步骤  
## 数据  
1.	打开 ree-pak-rs.exe，选择绿色框内list，推荐暂用 STM_Beta（重要，不要选错了）    
 
2.	把 fmt_RE_Motion_OBT.py 或 xxx_AutoLoad.py 脚本放到 Noesis 的插件目录（自行搜索）  
如: D:\Program Files\noesis\plugins\python  
（AutoLoadAll版不弹二级设置窗口，加载第一个ALL动画，然后导出分离FBX）  
  
## 动画
3.	运行 [RE_AnimTools_BulletS.ms](https://github.com/AniBullet/MotionReverse/blob/main/ms/RE_AnimTools_BulletS.ms) 脚本，选择好目标游戏  
4.	添加动画文件或者目录批量加载  
5.	Import之后用最下方修复工具修复帧率  

## 模型  
直接用blender插件：  
[RE-Asset-Library  ](https://github.com/NSACloud/RE-Asset-Library)  
注意设置好Assets路径  
可以带预览选择导出模型  

## 重定向  
BsRetargetTools 暂时只支持 biped 骨架，但是支持任意轴向。  
BsKeyTools 里面也有集成，叫做 FBX 转 CS   
