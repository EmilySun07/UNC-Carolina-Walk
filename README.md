# Carolina Walk · UNC Chapel Hill
一款非官方的校园方块漫游游戏。下载并解压项目，用支持 WebGL 2 的浏览器打开 `index.html`。游戏代码、样式和地图都在这个文件里，无需安装依赖。也可以在项目目录运行 `python3 -m http.server 8000`，访问 http://localhost:8000/ 。

## 125 E Rosemary Street
[停车楼街景](index.html#deck) 位于 Junction 北门对面。参考[开幕报道](https://chapelboro.com/news/development/chapel-hill-set-to-open-new-e-rosemary-street-parking-deck-on-monday)。七层外观和楼顶车位为近似建模，内部不可驶入。

## Innovate Carolina Junction
[137 E Franklin](index.html#junction) 与 [136 E Rosemary](index.html#rosemary) 两端均能进入。保持初始视角向前走，可穿过整栋楼。室内楼梯、咖啡台和连接走廊按游戏操作简化，不能作为实地导航。参考 [Launch Chapel Hill 到访说明](https://www.launchchapelhill.com/location)。

## Franklin Street · 街景
从玩法菜单或[四站街景](https://emilysun07.github.io/UNC-Carolina-Walk/#franklin)进入。左右切换，点「自由走」离开。参考 [Top of the Hill 楼层](https://www.thetopofthehill.com/contact)、[Varsity Theatre](https://commons.wikimedia.org/wiki/File:Varsity_Theatre_Franklin_Street_Chapel_Hill_NC.jpg)、[Carolina Coffee Shop](https://restaurantguru.com/Carolina-Coffee-Shop-Chapel-Hill) 和 [Sutton’s](https://www.ourstate.com/suttons-drug-store/)。[历史协会资料](https://chapelhillhistoricalsociety.org/suttons-159-e-franklin/)。店面比例和位置为近似，电影排片为虚构。两个 Sutton’s 点位保留旧编号，共用一处门面。

## The Pit · 环景
从「玩法」进入，或打开[五处校园取景点](https://emilysun07.github.io/UNC-Carolina-Walk/#pitwalk)。用左右箭头或屏幕按钮切换，点「自由走」可从当前地点出发。取景参考 2008–2015 年间的照片，部分店面陈设、颜色和景观经过简化。

## 认楼挑战
按 **N** 进入隐藏地名的认楼模式，按 **1、2、3** 或点选楼名作答，按 **J** 直接查看楼名与外观线索，再按 **N** 换一栋，按 **Esc** 退出。打开 `references.html`，筛选「逐栋精修」可直接跳到指定建筑。照片来源链接需要联网。

## 触屏操作
左手摇杆移动，右手拖动转向。点「玩法」选择骑行、自由飞行或小游戏。球场内点对准，长按投篮或射门，指针进入金色区时松开。鸟瞰可以拉近、拉远和切换地名。认楼进度与连对纪录保存在当前浏览器。

## 自由漫游
WASD 移动，鼠标转向，空格跳跃，C 切换视角，V 俯瞰，G 打开地图，M 搜索地点，I 查看玩法。

## 建模范围
V12.2 收录 647 个地点，包含街道、广场与运动场。52 栋建筑根据照片分别调整。模型采用方块化近似，尺寸、不可见立面、植被和通行路线含推测。认楼模式会临时隐藏部分遮挡视线的树木。请勿用于实际导航。

## 数据与参考
- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，地图数据遵循 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。
- [ArcGIS 地图资料](https://www.arcgis.com/home/item.html?id=c09dcfac919c4b7e9d54e08ab4187114)
- [Terrain Tiles / USGS NED](https://registry.opendata.aws/terrain-tiles/) 与 [NCFMP / NOAA](https://www.fisheries.noaa.gov/inport/item/49838)
- [逐栋照片来源](references.html) 含 Wikimedia Commons、Clio 等外部链接。照片版权归各自权利人所有，仓库未打包照片。

## 可选统计
仅在官方游戏网址、玩家允许后加载 Google Analytics，以 Cookie 估算玩家人数，分析设备、大致地区、来源、地标、挑战和活跃时长。可在玩法菜单中关闭。拒绝不影响游戏。统计报表未包含在公开仓库内。[Google 数据处理说明](https://policies.google.com/technologies/partner-sites)
