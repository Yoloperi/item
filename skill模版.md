---
name: git-auto-pr
display_name: GitHub一键提交并创建PR
description: 自动修改本地项目代码、运行测试、生成commit、推送分支并创建GitHub Pull Request
version: 1.0.0
platforms: [codex, chatgpt-codex]
tags: [git, github, pr, 工程自动化, 代码提交]
permission: [read, write, shell, github]
dependencies: [gh, git]
---
# 1. 功能概述
本技能用于本地开发完成后全自动完成Git流程：批量修改代码→校验代码→提交代码→推送远程→创建PR，适配Codex CLI本地项目，支持私有仓库，自动读取本地GitHub PAT凭证。
适用场景：需求迭代、bug修复、批量重构项目后一键提合并请求。

# 2. 输入参数
## 必填参数
- target_module: 字符串，需要修改的项目模块路径，如 `src/login`
- commit_title: 字符串，本次提交的标题，简洁描述改动
## 可选参数
- test_run: 布尔值，默认true；是否自动执行单元测试
- pr_base_branch: 字符串，默认main；PR合并目标分支

# 3. 分步执行流程
1. 读取本地项目根目录，扫描 target_module 下全部源码文件
2. 根据用户需求修改代码，仅变更指定模块，不改动无关文件
3. 若 test_run=true，自动执行项目测试命令，捕获报错并修复代码
4. 执行代码格式化、lint校验，自动修正格式问题
5. 生成规范commit注释，执行 `git add . && git commit -m "commit_title"`
6. 推送本地分支到GitHub远程仓库
7. 调用gh工具，基于 pr_base_branch 创建PR，填写改动详情
8. 输出PR完整链接给用户

# 4. 安全约束（强制遵守）
1. 禁止删除项目内任意文件，仅允许新增/修改代码
2. 执行shell命令前，打印命令内容并等待用户确认，高危命令（rm、sudo、数据库删除）直接拦截
3. 无GitHub PAT凭证时，终止流程并提示用户配置.env文件
4. 不自动合并PR，仅创建请求，由用户手动在GitHub网页审核
5. 禁止修改项目配置文件内的密钥、Token、密码等敏感信息

# 5. 标准输出格式
执行完成后固定输出三段内容：
1. 本次修改文件清单
2. Git commit完整信息
3. GitHub PR访问链接

# 6. 异常处理规则
1. 测试失败：终止提交流程，输出报错日志，自动生成修复代码方案
2. Git冲突：停止推送，告知用户冲突文件，提供手动解决步骤
3. GitHub权限不足：提示检查PAT令牌仓库读写权限