# 998a1ukohs 《增廣幼學須知鰲頭雜字大全》清康熙十七年書林文萃堂刻本

| | |
|---|---|
| book-index 条目 | [`998a1ukohs`](https://www.kaiyuanguji.com/book-index?id=998a1ukohs)（`Book/o/h/s/998a1ukohs-增廣幼學須知鰲頭雜字大全清康熙十七年書林文萃堂刻本.json`） |
| 所属作品 Work | `d59g2r4n0we8`《增廣幼學須知鰲頭雜字大全》（佚名 輯），四卷 |
| 底本 | 哈佛燕京圖書館 T 9308 2728（DRS 52498043，HOLLIS 990080869350203941），一册 |
| 原图根 | Commons `File:Harvard drs 52498043 增廣幼學須知鳌頭雜字大全 (full resolution).pdf`（64 页，sha1 `20bf1127…`） |
| 页表 | R2 `998a1ukohs/01` r001，126 页（`guji source pull yxat -w <本目录>`） |
| 册 id（引擎内） | `yxat`（册 yaml 在中心库，`guji db pull -w <本目录>`） |
| 控制台 URL 短 id | `youxue-aotou`（`workspace.yaml`） |

2026-10-27 A31 开档。开书经过与通用步骤见 ai-team `通用/新开一部书.md`。

## 这本书

| 项 | 值 |
|---|---|
| 页 | 源件 64 张：书衣、封底单页，其余 62 张一开一张图，按书脊拆成两个半叶（a 右、b 左；拆页表随页表登记）。cv 页 1＝书衣，叶 L 的 a/b ＝ 2L−2 / 2L−1，126＝封底 |
| 内容 | 叶 3 封面（內封「增廣幼學須知／鰲頭雜字大全」）＋图；叶 4–5 图；叶 6–17 幼學須知各门；叶 18–47 雜字（上栏插图配大字）；叶 48–62 杂项、表、图（叶 54–56 图表）；叶 63 牌记（書林文萃堂） |
| 版式 | 四周單邊粗框；**无界行**；大字正文夹双行小注；多数叶分上下两栏（鰲頭），上下栏是两路文字 |
| 管线 | `keben_free`（自由版式切分，A22 做，册 yaml 写 `pipeline: keben_free` 与逐页 `layout_hints`）。旧的 `keben_body_v2` 跑不了：本书没有界行、上下两栏，见 `reports/2026-10-27-试跑Step1-叠图.jpg` |

## 跑法

- **cv 版本**：册 yaml 没钉 `cv_version`（keben_free 还没发版），用 open-guji-cv dev ≥ `9b87894`（#757；人标 round6 起有 `fmt` 字段，旧 cv 不认）。
- **装 PaddleOCR**：keben_free 的可选步 `line_ocr`（#747，逐列读行给切字定区）要 `paddleocr>=3.2` 和 `paddlepaddle`，即 `pip install -e ".[cpu]"`（GPU 机先装 `paddlepaddle-gpu` 再 `.[gpu]`）。开跑前自检 `python -c "import paddleocr, paddle"`；没装 `guji pipeline` 会拒跑，加 `--allow-missing-deps` 则跳过 line_ocr、只按规则切字（结果不同，别混着比）。
- **册 yaml**：在中心库，A22 的改动放 ai-team `domain/CV/A22/youxue-aotou/`，由 A31 整份替换推库（A22 没有写权限）。
- **命令**：`guji db pull -w <本目录>`；`guji source pull yxat -w <本目录>`；`guji pipeline keben_free yxat -w <本目录> --pages all`。走任务库时 spec 带 `ws_glob: "998a1ukohs-*"`。

## 目录

| 路径 | 内容 | git |
|---|---|---|
| `data_full/yxat/` | 原图 1–126.png（约 1580×2950，RGB），R2 取 | 不进 |
| `products/`、`output/`、`cache/` | 产物、派生库 | 不进 |
| `reports/` | 报告 | 进 |
