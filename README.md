# blenderscenes

用 Blender 建模的 46 个无人机仿真场景：城市街区、中央商务区、校园、公园、山地，中国 GDP 前 20 城市和美国人口前 20 城市各一块核心地块，以及深圳的大疆天空之城。
每个场景一个目录：

| 文件 | 内容 |
|---|---|
| `scene.blend` | Blender 场景（网格、立面贴图）。用 zstd 压缩过，Blender 3.0 及以上直接打开，不用先解压 |
| `spec.yaml` | 生成这个场景的说明：每个物体的种类、位置、尺寸、样式、颜色（米，x 东 y 北 z 上，原点在地块中心的地面） |
| `preview.jpg` / `views.jpg` | 预览图、四个视角的检查图（图是转成高斯之后渲染的，不是 Blender 渲染） |
| `source.yaml` | 核心地块的来源记录：中心点经纬度、多少栋楼的高度来自地图、多少是猜的 |

GitHub 单个文件不能超过 100 MB，3 个场景的 `scene.blend` 压缩后仍超过，切成了 `scene.blend.part1`、`part2`…，用之前先拼起来：

```bash
cat scene.blend.part* > scene.blend
```

## 来源和署名

- `core_*`（核心地块）的路网、建筑轮廓、水系、绿地取自 OpenStreetMap，© OpenStreetMap contributors，按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/) 使用：再分发要保留这条署名。
- 地图上只有轮廓和路：楼的立面、没标高度的楼的高度、行道树、车、路灯都是按规则生成的，不是实测；少数地标（上海中心、世贸一号、大疆天空之城等）按公开资料和照片做了造型。
- 前五个建模场景是按规则生成的虚构场地，不对应真实地点。
- 这里没有放转好的高斯文件（每个场景 150–240 MB）；它们由 `scene.blend` 采样、烘焙光照得到。


## 建模场景

| 目录 | 场景 | 物体数 | `scene.blend`（压缩后 / 原始） |
|---|---|---|---|
| `urban_district` | 城市街区 | 1041 | 122 MB / 301 MB（2 段） |
| `cbd` | 中央商务区 | 718 | 131 MB / 309 MB（2 段） |
| `campus` | 大学校园 | 209 | 49 MB / 123 MB |
| `park` | 城市公园 | 103 | 52 MB / 175 MB |
| `mountain` | 山地 | 144 | 45 MB / 204 MB |

## 中国城市核心地块

| 目录 | 场景 | 物体数 | `scene.blend`（压缩后 / 原始） |
|---|---|---|---|
| `core_beijing_guomao` | 北京 · 国贸 CBD | 60 | 33 MB / 78 MB |
| `core_changsha_wuyi` | 长沙 · 五一广场（国金中心） | 174 | 46 MB / 122 MB |
| `core_chengdu_chunxi` | 成都 · 春熙路（国际金融中心） | 150 | 40 MB / 98 MB |
| `core_chongqing_jiefangbei` | 重庆 · 解放碑 | 82 | 47 MB / 115 MB |

## 点名要的地方

| 目录 | 场景 | 物体数 | `scene.blend`（压缩后 / 原始） |
|---|---|---|---|
| `core_dji_sky_city` | 深圳 · 大疆天空之城 | 68 | 46 MB / 110 MB |

## 中国城市核心地块

| 目录 | 场景 | 物体数 | `scene.blend`（压缩后 / 原始） |
|---|---|---|---|
| `core_foshan_qiandenghu` | 佛山 · 千灯湖 | 205 | 88 MB / 218 MB |
| `core_fuzhou_dongjiekou` | 福州 · 东街口 | 133 | 63 MB / 155 MB |
| `core_guangzhou_zhujiang` | 广州 · 珠江新城（花城广场） | 160 | 104 MB / 250 MB（2 段） |
| `core_hangzhou_qianjiang` | 杭州 · 钱江新城 | 68 | 65 MB / 155 MB |
| `core_jinan_quancheng` | 济南 · 泉城广场 | 162 | 42 MB / 109 MB |
| `core_nanjing_xinjiekou` | 南京 · 新街口 | 113 | 48 MB / 121 MB |
| `core_ningbo_sanjiangkou` | 宁波 · 三江口 | 120 | 38 MB / 102 MB |
| `core_qingdao_wusi` | 青岛 · 五四广场 | 105 | 51 MB / 126 MB |
| `core_quanzhou_zhonglou` | 泉州 · 钟楼（古城） | 318 | 28 MB / 85 MB |
| `core_shanghai_lujiazui` | 上海 · 陆家嘴 | 138 | 47 MB / 123 MB |
| `core_shenzhen_futian` | 深圳 · 福田中心区 | 101 | 48 MB / 126 MB |
| `core_suzhou_jinjihu` | 苏州 · 金鸡湖西岸（东方之门） | 87 | 77 MB / 191 MB |
| `core_tianjin_jinwan` | 天津 · 海河津湾 | 123 | 48 MB / 116 MB |
| `core_wuhan_hankou` | 武汉 · 汉口江汉路 | 76 | 39 MB / 99 MB |
| `core_wuxi_sanyang` | 无锡 · 三阳广场 | 80 | 47 MB / 118 MB |
| `core_zhengzhou_cbd` | 郑州 · 郑东新区 CBD（如意湖） | 106 | 78 MB / 190 MB |

## 美国城市核心地块

| 目录 | 场景 | 物体数 | `scene.blend`（压缩后 / 原始） |
|---|---|---|---|
| `core_us_austin` | 奥斯汀 · 市中心 | 387 | 37 MB / 91 MB |
| `core_us_charlotte` | 夏洛特 · 上城 | 275 | 25 MB / 74 MB |
| `core_us_chicago` | 芝加哥 · 卢普区（威利斯大厦） | 299 | 28 MB / 82 MB |
| `core_us_columbus` | 哥伦布 · 市中心（州议会） | 347 | 44 MB / 121 MB |
| `core_us_dallas` | 达拉斯 · 市中心 | 522 | 27 MB / 73 MB |
| `core_us_denver` | 丹佛 · 市中心 | 492 | 26 MB / 70 MB |
| `core_us_fort_worth` | 沃思堡 · 市中心日舞广场 | 537 | 29 MB / 83 MB |
| `core_us_houston` | 休斯敦 · 市中心 | 344 | 28 MB / 72 MB |
| `core_us_indianapolis` | 印第安纳波利斯 · 纪念碑环岛 | 224 | 28 MB / 79 MB |
| `core_us_jacksonville` | 杰克逊维尔 · 市中心河滨 | 474 | 33 MB / 91 MB |
| `core_us_los_angeles` | 洛杉矶 · 市中心邦克山 | 468 | 37 MB / 106 MB |
| `core_us_new_york` | 纽约 · 曼哈顿下城（世贸中心） | 651 | 70 MB / 181 MB |
| `core_us_oklahoma_city` | 俄克拉何马城 · 市中心（德文大厦） | 272 | 37 MB / 103 MB |
| `core_us_philadelphia` | 费城 · 中心城（市政厅） | 588 | 57 MB / 164 MB |
| `core_us_phoenix` | 菲尼克斯 · 市中心 | 388 | 13 MB / 48 MB |
| `core_us_san_antonio` | 圣安东尼奥 · 市中心（阿拉莫、河滨步道） | 509 | 31 MB / 92 MB |
| `core_us_san_diego` | 圣迭戈 · 市中心 | 424 | 19 MB / 61 MB |
| `core_us_san_francisco` | 旧金山 · 金融区（赛富时大厦） | 576 | 69 MB / 171 MB |
| `core_us_san_jose` | 圣何塞 · 市中心 | 497 | 30 MB / 93 MB |
| `core_us_seattle` | 西雅图 · 市中心（哥伦比亚中心） | 321 | 33 MB / 91 MB |
