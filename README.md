> [!IMPORTANT]
> **本仓库保留 v1.1 拆分版，供旧存档和历史查阅。** 剧本、卿族政治和局势已合并到 [《东周列国-春秋（BC636）》](https://github.com/organization-chunqiu-for-ck3/Chunqiu)。新开局请从整合仓库构建，只启用对应母版和一个整合子模组。请勿与旧分模组叠加。

# 春秋列国志 · 局势

两个局势共用前636年冬剧本。进入游戏后，可通过「观天下之势」查看本国身份、盟誓与列国局面。

- **华夷之辨**　记录各国是否被承认为诸夏，处理接触、往来与承认。承认状态随国家头衔保存。
- **礼乐征伐**　天子与霸主分立。开局王室权威为 35，天下秩序为 55。诸侯可选择尊王、攘夷、争取盟主或观望。会盟、勤王、兼并、平叛和废立都会牵动局势。

诸夏与非诸夏之间的兼并按方向判断，进入礼崩乐坏后停止兼并扣分。可在 [开局诸夏名册](reference/cq_huayi.psv)、[局势定义](src/common/situation/situations) 和 [事件结算](src/common/scripted_effects/cq_world_signals.txt) 查看配置。

### v1.1 的模块搭配

仅搭配剧本也能使用两项局势，沿用修订后的疆域与五国贡约。若同时启用卿族政治，霸主救援会接入朝议与军书。复国志向、请求接纳和国内征召规则由卿族政治提供。前770年开局不会启用这套前636年的局势交互。

### 何时能由天子主持会盟

「诸侯争霸」阶段，王室权威至少 70、天下秩序至少 60，且天子还都并能亲政，连续两次年议满足条件后才能转入「政出天子」。[局势切换](src/common/scripted_effects/cq_world.txt)会同步刷新天子的身份。

「观天下之势」会区分王室、直属封臣、奉周和未奉周的独立诸侯。即便天子主持会盟，独立诸侯也保留财赋和军队。

## 依赖与加载顺序

适用于 CK3 1.21.2 和 [《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105) 1.21.2.1。请把母版放在播放集最上方，再按下表从上到下启用所选模块。

| 模块 | 依赖关系 | 目录 |
| --- | --- | --- |
| [春秋列国志 · 前636年冬](https://github.com/organization-chunqiu-for-ck3/Chunqiu-Scenario) | 必需 | `cq_scenario` |
| [春秋列国志 · 卿族政治](https://github.com/organization-chunqiu-for-ck3/Chunqiu-Politics) | 可选 | `cq_politics` |
| 春秋列国志 · 局势 | 可选 | `cq_situations` |

卿族政治与局势可以分别启用，同时启用可让霸主救援接入朝议、军书和战后贡献结算。完整组合中，局势要排在卿族政治之后。

请将所选模块一起更新，为拆分版新建播放集和新存档。不要同时启用《春秋列国志（BC636）》整合版。前770年开局沿用母版的卿议与局势，推进到前636年也不会切换制度。两个开局共用汉地地图。[大梦春秋 V3 Fix](https://github.com/organization-chunqiu-for-ck3/Chunqiu-fix) 面向前770年剧本，与本套件有同路径文件，请放在另一播放集。

## 构建与安装

每个选用的仓库都要单独构建。使用 **Python 3.10 或更高版本**，只需标准库。在本仓库根目录运行下列命令。

```powershell
python -B build.py
```

构建器读取已安装的 CK3 和工坊母版，校验上游文件，在本地复原 3 项差量，输出共 53 个模块文件。若未找到 Steam 库，可将下例路径换成本机实际目录。

```powershell
python -B build.py --parent "E:/Steam/steamapps/workshop/content/1158310/3828404105" --game "E:/Steam/steamapps/common/Crusader Kings III/game"
```

1. 关闭游戏和启动器。将 `dist/mod/cq_situations/` 与 `dist/mod/cq_situations.mod` 一起复制到文档目录下的 `Paradox Interactive/Crusader Kings III/mod/`。
2. 重新打开启动器，按上表启用模组，选择前636年冬开局。
3. 若提示上游版本不匹配，请核对提示中的具体文件和母版版本。若输出目录已有其他版本，可用 `--out` 指向一个新的空目录。

## 源码与校验

- [src](src) 存放可编辑的 CK3 脚本及本模块资源。[reference](reference) 是供查证的资料，修改资料表不会自动改写脚本。
- [module.json](module.json) 记录输出清单、散列值与上游差量。差量中的区间在去除 UTF-8 BOM、统一 LF 后按字符位置取值，左闭右开，字符串表示新增内容。
- `python -B build.py --check` 在内存中校验。试改现有 `src` 文件可用 `python -B build.py --dev --out dist/test`，仍会核对上游与差量结果。
- 文件有按加载顺序覆盖的兼容定义。请保留各模块目录与描述符，避免直接把三个源码目录合并。

感谢《大梦春秋III》制作组。此项目是玩家制作的子模组，使用时仍需安装游戏与母版。
