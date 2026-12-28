# Contributing · 参与贡献

[English index](README.md) · [中文目录](README_CN.md) · [Source audit](docs/evidence.md)

A useful entry answers one concrete question about operating a robot. Good contributions include a new interface, a reproduction, a failed transfer result or a correction to an existing claim.

欢迎补充具体的机器人交互机制、复现结果、迁移失败案例和勘误。

## Add a project · 新增项目

1. Inspect the official repository and identify the commit and relevant source paths. For a paper-only result, put it in the survey with a publication link and mark its implementation status.
2. Update both indexes, the bilingual source audit and the [CSV](data/projects.csv). Give the reader one mechanism and one reproducibility caveat.
3. Link the original score with its task set, split, number of attempts, model, observation privileges and metric. Attribute author-reported results. Label your own reproductions and provide the configuration.
4. Verify links and remove secrets, personal identifiers, private workspace paths and unpublished logs. Link upstream assets in place.

新增项目请给出官方仓库、具体提交及源码位置，同时更新中英文索引、源码核查页和 CSV。只有论文时放入专题综述，注明实现状态。提供指标时附原始来源与实验条件，注明属于原作者报告还是独立复现。提交前检查链接，清理隐私信息，不复制上游资产。

## Correction template · 勘误模板

- Page and disputed claim / 页面与原说法
- Evidence at a specific revision / 指定版本的直接证据
- Suggested wording and scope / 建议改法和适用范围
- Reproduction environment if applicable / 复现环境（如有）

For a reproduction, the [paired evaluation protocol](docs/protocol.md) provides a minimal record format.
