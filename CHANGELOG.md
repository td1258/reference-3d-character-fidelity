# 修改记录

标签：#修改记录 #角色技能

## 1.0.0 · 2026-12-04

- 文件：SKILL.md、agents/openai.yaml、references/style-atlas.md、references/manifest.json、references/images/ 下7张原图。
- 原因：用户要求基于8张附件建立高保真脸型、体型和表情转译技能；重复样本按哈希校验归档。
- 影响：新增独立技能，不修改原有自然比例系列或既有角色输出。身份图与风格图明确分工，保留原样复现路径。
- 验证：结构与资源完整性校验；尚未用新目标图生成测试，不声称实现像素级1:1。
- 回滚：移除 ~/.codex/skills/reference-3d-character-fidelity 的注册链接，删除本技能目录；工作区 CHANGELOG.md 移除对应条目即可。原附件不变。

## 1.1.0 · 2026-12-05

- 涉及文件：SKILL.md、agents/openai.yaml、CHANGELOG.md；工作区 CHANGELOG.md。
- 原因：用户明确体型按照片呈现，日常照与变身照分别交付。
- 影响：默认输出两个独立文件；若要三视图，每套三视图各一张。换装保留原胖瘦、肩腰腹与臀腿轮廓，移除双套装两行合图默认。
- 验证：技能格式校验与交付规则冲突检查；本次未生成图片。
- 回滚：从 backups/reference-3d-character-fidelity-1.0.0 恢复 SKILL.md、agents/openai.yaml、CHANGELOG.md，移除工作区本次日志条目。

## 1.2.0 · 2026-12-05

- 文件：SKILL.md、references/paired-transformation.md、references/images/paired-slender-source.png、paired-stocky-source.png。
- 原因：用户确认“可以很夸张，也要很像”，纠正只改材质和冻结比例的误解。
- 影响：允许按原人物特征方向放大或压缩造型，保留胖瘦类别和辨识点；双图分交付不变。新增两组成对转译依据。
- 验证：技能格式校验；成对样本目视检查。出图相似性另行验收。
- 回滚：从 backups/reference-3d-character-fidelity-1.1.0 恢复原文件，删除本次新增参考与日志条目。

## 1.3.0 · 2026-12-05

- 修改 SKILL.md、references/paired-transformation.md、CHANGELOG.md。
- 原因：用户明确头大身体小，否定长脸长颈与五官畸变式夸张。
- 影响：以整体头身比例为夸张重点，保持面部关系与原胖瘦，禁止移植长颈和厚唇。
- 验证：技能格式校验；出图另外验收。
- 回滚：从 backups/reference-3d-character-fidelity-1.2.0 恢复对应文件。

## 1.4.0 · 2026-12-05

- 修改SKILL.md，撤回固定大头小身体解读，改为本人头脸结构与完整角色设计并行验收。
- 原因：用户指出不是单纯放大局部。影响：只改判断协议，不宣称已稳定复现样本。
- 回滚：backups/reference-3d-character-fidelity-1.3.0。

## 1.5.0 · 2026-12-05

- 文件：SKILL.md、references/approved-style.md、references/images/approved-burgundy-style.png、CHANGELOG.md。
- 原因：用户明确认可酒红礼服图“有那个感觉”，保存为实际风格方向。
- 影响：后续以该图的完整角色造型为风格基准；身份、体型、两套一致性仍独立验收。本次不出图，不改旧图。
- 验证：归档图片与用户附件哈希一致；技能格式校验。
- 回滚：从 backups/reference-3d-character-fidelity-1.4.0 恢复SKILL.md和CHANGELOG.md，删除本次新增说明和图像，移除工作区对应日志。

## 1.6.0 · 2026-12-05

- 文件：SKILL.md、references/style-atlas.md、references/approved-style.md、CHANGELOG.md。
- 原因：用户再次要求严格参考原始成人三维角色组，纠正历史酒红礼服图被误记为认可基准。
- 影响：原始成人02—07为严格风格依据，身份与胖瘦仍来自本人照片；不混用儿童、油画和旧试图，不设统一头身比。不改图片、不自动生图。
- 验证：六张独立成品与用户Downloads原图哈希一致，技能格式校验。
- 回滚：从 backups/reference-3d-character-fidelity-1.5.0 恢复本次四个文件，移除工作区对应日志。

## 1.7.0 · 2026-12-07

- 涉及：SKILL.md、agents/openai.yaml、references/worker-default-20261207.md/.json、references/images/ 下本次两张医生风格原图与工人新版；本技能及工作区 CHANGELOG.md。
- 原因：用户指定今后输入人物图片都按本次工人新版方向生成，并要求直接看到最终效果。
- 影响：默认改为单套原衣着的一张左肖像右三视图；旧双套装保留为按需模式。原人物负责身份，归档样本负责风格，不移植工人特征；不修改其他技能或旧图片。
- 验证：技能格式、参考路径、归档哈希及安装符号链接检查；已有工人真实生成样本，未额外生成新人物，不声称通用身份还原已验证。
- 回滚：从 backups/reference-3d-character-fidelity-1.6.0-before-worker-default 恢复 SKILL.md、agents/openai.yaml、技能CHANGELOG.md；workspace-CHANGELOG.md恢复工作区日志。移除本次新增worker-default文档、清单及三张样本。

## 2026-12-07 · GitHub仓库发布准备

- 文件：README.md、.gitignore、CHANGELOG.md；工作区CHANGELOG.md。
- 原因：用户要求上传GitHub，提供独立可安装的技能仓库。
- 影响：仅发布本技能及必要参考资源，目标为td1258/reference-3d-character-fidelity私有仓库；不包含工作区备份和历史输出，不改变生成规则。
- 验证：技能格式、引用路径与发布文件清单检查；推送后核对远程提交。
- 回滚：发布新增文档可通过Git提交回退；不删除原始技能和样本。仓库可由所有者在GitHub管理。

## 2026-12-07 · 仓库公开

- 文件：README.md、CHANGELOG.md；工作区CHANGELOG.md。
- 原因：用户明确要求“公开”。
- 影响：td1258/reference-3d-character-fidelity由私有改为公开，任何人可查看和下载技能及参考图片；生成规则不变。
- 验证：核对GitHub仓库可见性与远程提交。
- 回滚：可将仓库改回私有并回退本次文档提交；已被他人下载的副本无法收回。

## 1.8.0 · 2026-12-07 · 通用公开版

- 文件：SKILL.md、README.md、LICENSE、ASSETS.md、references/*.json、CHANGELOG.md；工作区CHANGELOG.md。
- 原因：用户明确技能要公开给大家使用，而非仅公开个人备份。
- 影响：补充独立安装、调用示例、工具能力边界、图片与文字许可区分；清除来源清单的本机绝对路径。默认角色风格与构图不变，旧参考资源保留。
- 验证：技能校验、相对链接、图片摘要、无本机绝对路径检查；不额外收费生成图片，不声称已在全部平台执行安装。
- 回滚：Git回退本次提交；本地备份位于backups/reference-3d-character-fidelity-1.7.0-before-public-edition。
