# 惠州漫游

[![合江楼夜景和惠州漫游](assets/share.jpg)](https://xiaoheikejiliu.github.io/huizhou-roam/)

**[打开惠州漫游](https://xiaoheikejiliu.github.io/huizhou-roam/)**

从两江交汇处出发，飞过惠州西湖和泗洲塔。你也可以先看 60 秒的城市短片，在任何镜头点「从这里漫游」，接过摄影机。

[惠州大桥驾驶](https://xiaoheikejiliu.github.io/huizhou-roam/?mode=drive)　[水东街步行](https://xiaoheikejiliu.github.io/huizhou-roam/?mode=walk)　[第 29 秒的水东街](https://xiaoheikejiliu.github.io/huizhou-roam/?mode=film&t=29)

## 玩法

| 模式 | 键盘与鼠标 |
| --- | --- |
| 飞行 | 按 1 切入。拖动画面环视，W、A、S、D 移动，Q 上升，E 下降，Shift 加速，滚轮调节视角 |
| 步行 | 按 2 进入水东街。W、A、S、D 移动，拖动环视，Shift 快走 |
| 驾驶 | 按 3 进入惠州大桥。按 W 加速，A 和 D 转向，按住 S 减速并倒车，空格刹车，H 开关弯道辅助 |
| 通用 | R 复位，Esc 返回首页。点左上角的问号可查看操作 |

手机上可同时按油门和方向键，建议横屏试驾。使用支持 WebGL 2 的新版本浏览器，并开启硬件加速。首次进入漫游时会显示加载进度。场景出现后就能操作，高清纹理会在后台加载。只有打开短片时才会加载影片。若浏览器未启用 WebGL 2，仍可单独播放短片。

## 作品范围

本作以惠州市惠城区为中心，按公开数据与艺术设计重建。驾驶路线沿惠州大桥轴线设计，包含两端模拟回弯，总长约 1.97 公里。部分建筑高度、街景和桥面经过艺术调整。灯光秀属于虚拟编排。作品仅供观赏与互动体验，不适用于测绘或导航。

## 数据与素材

- 路网、湖岸和水体来自 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，经 [OpenFreeMap](https://openfreemap.org/) 提供。
- 建筑采用 [Overture Maps Foundation](https://docs.overturemaps.org/attribution/) 2026-11-18.0 的数据，含 OpenStreetMap 以及 Qian Shi 等人的 [A first high-quality vector data of buildings in East Asian countries based on a comprehensive large-scale mapping framework](https://doi.org/10.5281/zenodo.8174931)，Zenodo，2023，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
- 数据经过区域裁切、坐标转换、轮廓简化、植被布置和楼高估算。[派生地图数据库](scene/map.json) 按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 分享。坐标单位为米，X 向东、Z 向南。网页加载的二进制场景包内含同一份地图的无损压缩版本。
- 周边山地使用 [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) 的高程数据。部分环境光、材质和植被取自 [Poly Haven](https://polyhaven.com/)，按 [CC0](https://polyhaven.com/license) 使用。
- 三维引擎采用 [Three.js](https://threejs.org/)，见 [MIT 许可](scene/THREE-LICENSE.txt)。影片使用 Blender Cycles 渲染，配乐为原创，普通话旁白为合成语音。
- 创作流程参考 [@servasyy_ai 的曼哈顿漫游教程](https://x.com/servasyy_ai/status/2125581736159690853)。
