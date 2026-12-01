# qtgame-war 状态报告

## 已实现

- **孟良崮·六纵推演**（`index.html`）：单文件 HTML——六边形地图、单位移动/攻击、垛庄封口与援军机制、战报、分步新手引导，浏览器直接打开可玩
- **站点发布**：push main → OSS 发布桶 + CDN（见 `.github/workflows/deploy-site.yml`）

## 未实现

- 参谋长（LLM）层：意图 → 作战选项翻译（历史原型见 git 记录）
- 情报系统、意图集成、命令协议（Phase C；旧 roadmap 见 git 记录）

## 差距

- 单文件原型无测试；数据与逻辑耦合在 `index.html` 内，尚无剧本数据层
