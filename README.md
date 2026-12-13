# huban-legal

SkiYou（滑伴）的公开文档与开放数据。

## 法律文档

| 文档 | 中文 | English |
|---|---|---|
| 隐私政策 | [index.html](https://vbp82zc55w-source.github.io/huban-legal/) | [privacy-en.html](https://vbp82zc55w-source.github.io/huban-legal/privacy-en.html) |
| 用户协议 | [index.html](https://vbp82zc55w-source.github.io/huban-legal/) | [terms-en.html](https://vbp82zc55w-source.github.io/huban-legal/terms-en.html) |
| 支持 | [support.html](https://vbp82zc55w-source.github.io/huban-legal/support.html) | [support-en.html](https://vbp82zc55w-source.github.io/huban-legal/support-en.html) |

## 开放数据

| 文件 | 说明 |
|---|---|
| [trails-osm.json](https://vbp82zc55w-source.github.io/huban-legal/trails-osm.json) | 雪道折线，19 个雪场 / 1719 条（约 750 KB） |
| [ODbL-1.0.txt](https://vbp82zc55w-source.github.io/huban-legal/ODbL-1.0.txt) | Open Database License 全文 |

数据来自 OpenStreetMap 社区（`piste:type=downhill`），经按雪场范围抓取、名称与难度归一化、坐标保留 5 位小数处理。

**许可**：Open Database License (ODbL) 1.0。可自由使用（含商业用途），需署名 `© OpenStreetMap contributors`；若分发衍生数据库，需同样以 ODbL 提供。

**免责**：社区整理数据，可能错误或过时，不可用于导航、安全判断或任何高风险用途。

## 雪道数据格式

```json
{
  "version": 1,
  "source": "OpenStreetMap (ODbL)",
  "resorts": [
    { "id": "whistler", "name": "Whistler Blackcomb",
      "trails": [ { "n": "Ego Bowl", "d": "beginner", "p": [[50.1163, -122.9481]] } ] }
  ]
}
```

- `n` 雪道名；`d` 难度（beginner / intermediate / advanced / expert / freeride / unknown）
- `p` 经纬度点列 `[lat, lon]`
