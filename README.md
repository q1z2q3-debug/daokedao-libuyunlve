# 润泽说 道可道之禮部韻略

宋 丁度等 撰《禮部韻略》通释。五卷，二百六韻，官定同用独用；本编按一百六部逐部落课，凡一百十课（卷首四课＋一百六部）。

- 阅读站：<https://q1z2q3-debug.github.io/daokedao-libuyunlve/>
- 总目：<https://q1z2q3-debug.github.io/daokedao-libuyunlve/mulu.html>
- 叙：<https://q1z2q3-debug.github.io/daokedao-libuyunlve/intro.html>

## 立书之旨

不以字表立书，而以「官韵之裁」立书：二百六韻如何按同用独用併为一百六部，四声如何相承，试场如何许押，一一指其处。故每课六段（篇题、所训、条例、读法、图说、断语），条例必注广韵原目（第几韻），四声必列相承之部。

## 四书一线

禮部韻略（二百六）→ 平水韻（一百六）→ 佩文詩韻（一百六）→ 詞林正韻（十九部）。本编居其首，故卷首第四课专述此谱系。

## 结构

```
book/k/001-110.md      课页（六段体，繁体正文）
book/chapters.json     课目（四导读＋一百六部，按五卷分组）
book/叙.md  體例.md     叙与体例（含与原书不合者三事，不虚补）
scripts/fig/           图一（Pillow 纸本）、图二（手写 SVG）、田字格
scripts/build_site.py  站点生成器（改产物 HTML 无效，须重建）
scripts/mkfont.py      站内宋体子集（缺字须 0）
scripts/make_qr.py     APK 二维码
scripts/build_apk_assets.py  灌 APK 资产
docs/                  Pages 站点（main:/docs）
```

## 底本

字表口径为家藏《佩文詩韻》整理本一百六韻字表，实收 9137 字（去重后计），非《禮部韻略》原书所收；韵略原收字少于此，其确数今不得见。凡与原书不合者，具见 `book/體例.md` 第五节，不虚补一字。

## 许可

正文 CC BY-NC-SA 4.0；`scripts/` MIT。

润泽说　道可道系列　第五十九部
