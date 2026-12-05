# Teacher Skill

把教学主题制作成 **8页B版手绘讲课课件**，配套生成 **每节5道单选题、答案集中在最后** 的独立练习PDF。

仓库名称为 `teacher-skill`，技能内部名称保留为 `skill-teacher`，调用时使用 `$skill-teacher`。

## 默认效果

- 8页纯讲授内容，标题融入第一页，总结融入最后一页。
- 暖米白方格纸、炭灰手绘线条、蓝黄红重点标记，16:9版式。
- 直接生成B版，不额外生成三版预览。
- 课件不插入例题、选择题或答案页。
- 练习另做A4文本PDF：每章或教学单元5道原创单选题，四个选项。
- 所有题目在前，答案速查与逐题简析集中置后。
- 交付PPTX、讲课PDF、练习PDF、逐页PNG、内容大纲和完整ZIP。

用户本次明确指定的页数、风格、题型和交付格式优先于默认设置。

## 视觉参考

![B版课件风格参考](assets/b-style-reference.png)

参考图用于学习视觉风格，不限定学科，也不复制其中的化学知识。

## 安装

把本仓库下载或克隆到使用环境的技能目录，并将目录命名为 `skill-teacher`。应保留以下结构：

```text
skill-teacher/
├── SKILL.md
├── agents/openai.yaml
├── assets/b-style-reference.png
├── references/
│   ├── production.md
│   └── exercises.md
└── scripts/
    ├── package_deck.py
    └── build_exercises.py
```

技能由支持读取 `SKILL.md` 的代理运行。制作讲课图片需要当前会话提供原生图片生成工具；仓库中的Python脚本仅负责排版和封装，不负责生成幻灯片图片。

## 使用示例

```text
用 $skill-teacher 做人教版高中生物“细胞的能量供应和利用”。
```

```text
用 $skill-teacher 做人教版化学“原子结构到元素周期律”。
```

```text
用 $skill-teacher 做欧姆定律，6页，不要练习册。
```

默认按教材章节组织题量。例如四个教学单元对应20题，练习册页数不计入8页课件。

## 本地脚本

安装脚本依赖：

```bash
python -m pip install -r requirements.txt
```

将审核过的图片封装为课件：

```bash
python scripts/package_deck.py path/to/manifest.json --output path/to/new-deck --pptx
```

生成独立练习册：

```bash
python scripts/build_exercises.py path/to/questions.json --output path/to/new-exercises
```

输入格式、审核要求见 [课件制作说明](references/production.md) 和 [练习册说明](references/exercises.md)。
脚本要求输出目录为空或不存在，以避免覆盖旧成果。

练习册需要中文字体。Windows默认检测微软雅黑；其他环境可使用：

```bash
python scripts/build_exercises.py path/to/questions.json --output path/to/new-exercises --font path/to/chinese-font.ttf --font-bold path/to/chinese-bold.ttf
```

可选的 `gpt-image2-ppt-skills` 编译辅助不包含在本仓库中；没有它时，技能仍可按完整提示规范使用原生图片工具。

## 校对与限制

- 逐页检查文字、图示、公式、页码及裁切后才标记审核通过。
- 每道题需独立核对唯一正确选项，再生成练习PDF。
- 导出后回渲染检查，不能以脚本执行成功替代视觉校对。
- PPTX与讲课PDF采用整页图片，正文不能作为独立文本框直接编辑；另附文本大纲。
- 本仓库不包含账号凭据、个人目录配置、教材扫描件或历史课程成品。
