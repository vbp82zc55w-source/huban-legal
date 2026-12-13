# SkiYou 雪道数据（开放数据）

本目录提供 SkiYou（滑伴）使用的雪道折线数据，供任何人按 **ODbL 1.0** 自由使用。

## 文件

| 文件 | 说明 |
|---|---|
| `trails-osm.json` | 雪道折线数据（19 个雪场 / 1719 条雪道，约 750 KB） |
| `ODbL-1.0.txt` | Open Database License 1.0 全文 |

## 数据格式

```json
{
  "version": 1,
  "source": "OpenStreetMap (ODbL)",
  "resorts": [
    {
      "id": "whistler",
      "name": "Whistler Blackcomb",
      "trails": [
        { "n": "Ego Bowl", "d": "beginner", "p": [[50.1163, -122.9481], ...] }
      ]
    }
  ]
}
```

- `n` 雪道名，`d` 难度（beginner / intermediate / advanced / expert / freeride / unknown）
- `p` 经纬度点列 `[lat, lon]`

## 下载地址

```
仓库：https://github.com/vbp82zc55w-source/huban-legal/tree/main/open-data
直链：https://vbp82zc55w-source.github.io/huban-legal/open-data/trails-osm.json
许可：https://vbp82zc55w-source.github.io/huban-legal/open-data/ODbL-1.0.txt
```

## 来源与许可

```
数据来源：OpenStreetMap contributors（https://www.openstreetmap.org）
原始标签：piste:type=downhill
处理：按雪场范围抓取、名称与难度归一化、坐标保留 5 位小数
许可：Open Database License (ODbL) 1.0
```

## 使用要求

1. 署名：`© OpenStreetMap contributors`
2. 若你基于本数据制作并分发衍生数据库，需同样以 ODbL 1.0 提供
3. 不要暗示 OpenStreetMap 或 SkiYou 的官方背书

## 免责声明

雪道数据为社区整理，可能存在错误或过时，**不可用于导航、安全判断或任何高风险用途**。
SkiYou 中的「雪道识别」为基于轨迹的近似匹配，仅供参考。

## 更新

```bash
python3 scripts/抓雪道数据.py          # 全量
python3 scripts/抓雪道数据.py whistler # 单个雪场
```

抓取脚本在仓库 `scripts/抓雪道数据.py`。
