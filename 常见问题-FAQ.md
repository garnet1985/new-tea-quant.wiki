# 常见问题 FAQ

## 安装相关

### Q: 安装时报数据库连接错误怎么办？

先确认：
1. 数据库服务启动了吗？
2. `userspace/system/config/database/` 下的配置文件填对了吗？
3. 数据库用户有没有权限创建表？

如果都没问题，把错误信息贴到 [Issue](https://gitee.com/garnet/new-tea-quant/issues) 里。

### Q: 数据在哪里下载？

仓库自带了一小部分演示数据，足够跑通示例。

想要更完整的数据（约 3 年全 A 股），去 [官网注册](https://new-tea.cn/zh-hans/user/) 后下载，放到 `initialization/data/` 目录，然后运行：

```bash
python cli.py id -f
```

## 使用相关

### Q: 怎么写自己的策略？

复制 `userspace/strategies/_template/empty_strategy/` 到 `userspace/strategies/` 下你自己的目录，改 `settings.py` 和 `strategy.py` 就行。

详见 [策略开发指南](#策略开发指南)。

### Q: 四步回测是什么意思？

NTQ 把回测拆成了四层，每层独立运行、独立出报告：

1. **枚举** — 你的策略在历史上找到了多少次机会？
2. **价格因子** — 每次机会的单笔盈亏如何？胜率多少？
3. **组合模拟** — 真金白银投进去，资金曲线怎么走？
4. **决策者** — 换做是你，会怎么操作？和机器比怎么样？

详细说明见 [核心概念](#核心概念)。

### Q: AI 助理怎么用？

需要先配置 API Key。步骤见 [官网教程](https://new-tea.cn/zh-hans/setup-AI) 。

配置好后在命令行运行：

```bash
python launcher.py
```

打开 Web UI 里就能找到 AI 助理。

### Q: 支持实盘交易吗？

不支持。NTQ 只做回测和扫描，不提供交易功能。你可以通过 adapter 模块自己接入交易平台。

## 数据相关

### Q: 支持哪些数据源？

内置支持 Tushare、东方财富、新浪等。你也可以自己写数据源接入。

### Q: 数据存在哪里？

存在你本地的数据库（MySQL 或 PostgreSQL）里，完全在你自己的电脑上。

## 开发相关

### Q: 怎么提交 Bug？

去 [Issue 页面](https://gitee.com/garnet/new-tea-quant/issues) ，按模板填写就行。

### Q: 可以贡献代码吗？

当然可以！先看 [CONTRIBUTING.md](https://gitee.com/garnet/new-tea-quant/blob/master/CONTRIBUTING.md) 。