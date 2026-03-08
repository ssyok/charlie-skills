# Charlie Skills

一个 Claude Code 技能集合项目，包含各种实用的 Claude Code 技能。

## 项目介绍

Charlie Skills 是一个开源项目，旨在收集和分享高质量的 Claude Code 技能。这些技能可以帮助用户更高效地使用 Claude Code 完成各种任务。

## 技能列表

### 当前可用技能

1. **running-clothing-advisor** - 户外跑步科学穿衣建议系统
   - 基于科学研究的户外跑步穿衣建议
   - 考虑温度、湿度、风速、跑步强度等条件
   - 提供分层穿衣指导、材料选择建议和特殊防护措施

### 计划添加的技能
- 更多技能正在开发中...

## 安装和使用

### 安装单个技能

1. 进入 Claude Code 的技能目录：
   ```bash
   cd ~/.claude/skills
   ```

2. 克隆或下载所需的技能：
   ```bash
   # 例如安装 running-clothing-advisor
   git clone https://github.com/yourusername/charlie-skills.git
   cd charlie-skills/skills/running-clothing-advisor
   cp -r . ~/.claude/skills/running-clothing-advisor/
   ```

3. 重启 Claude Code 或重新加载技能

### 安装所有技能

```bash
cd ~/.claude/skills
git clone https://github.com/yourusername/charlie-skills.git
cd charlie-skills
./install-all.sh  # 如果有安装脚本
```

## 技能详情

### running-clothing-advisor

**功能描述：**
基于科学研究的户外跑步穿衣建议系统。根据温度、湿度、风速、跑步强度等条件，提供详细的分层穿衣指导、材料选择建议和特殊防护措施。

**使用场景：**
- 询问跑步穿衣建议
- 户外运动服装选择
- 不同天气条件下的跑步装备
- 分层穿衣指导
- 基于科学原理的跑步服装建议

**科学原理：**
- 人体热调节机制
- 环境变量影响（温度、湿度、风速）
- 材料科学（合成纤维、纯羊毛、棉质陷阱）
- 三层穿衣系统（基底层、中间层、外壳层）

## 贡献指南

欢迎贡献新的技能或改进现有技能！

### 如何贡献

1. Fork 本仓库
2. 创建新的技能目录或改进现有技能
3. 提交 Pull Request
4. 确保技能文档完整且包含测试用例

### 技能开发规范

1. **目录结构：**
   ```
   skill-name/
   ├── README.md      # 技能说明文档
   ├── SKILL.md       # Claude Code 技能文件
   ├── evals/         # 评估文件
   │   └── evals.json # 测试用例
   └── examples/      # 使用示例（可选）
   ```

2. **文档要求：**
   - 清晰的技能描述
   - 使用场景说明
   - 安装和使用方法
   - 示例输入输出

3. **测试要求：**
   - 至少包含3个测试用例
   - 覆盖主要使用场景
   - 预期输出明确

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 联系方式

- GitHub: [yourusername](https://github.com/yourusername)
- 问题反馈: [Issues](https://github.com/yourusername/charlie-skills/issues)

## 更新日志

### v1.0.0 (2026-03-08)
- 初始版本发布
- 添加 running-clothing-advisor 技能