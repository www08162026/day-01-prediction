# 每日作业报告

## 1. 本日问题

- 里程碑：day-01
- 学生或小组：LHL
- 使用者：准备历史展览、希望解释数据和模型局限的博物馆教育团队
- 真实输入：Kaggle Titanic `train.csv`（891 名真实乘客记录，12 列）
- 需要的输出：基线与候选在同一 223 行留出测试上的指标对比，以及预测错误乘客行的真实列表
- 与使用者最相关的错误：幸存者被漏判（假阴性）——博物馆团队最关心的"谁活下来"被系统漏掉
- 本日产品边界：只解释历史数据上的预测表现，不做因果或现代救援主张

## 2. 真实数据或真实课程输入

- 所有者/发布者：Kaggle 用户 hesh97 发布的数据集
- 标题：Titanic Dataset (train.csv)
- 原始 URL：https://www.kaggle.com/datasets/hesh97/titanicdataset-traincsv
- 许可标签或使用许可：Kaggle 数据集许可，仅限本课程用途
- 下载/取得日期：2026-08-17
- 预期文件与结构：`data/raw/train.csv`，891 行、12 列
- 检查命令：`python train.py --check-data`
- 实际检查结果：`REAL DATA CHECK PASSED`；rows: 891；columns: 12；survived_counts: {0: 549, 1: 342}；missing_age: 177；missing_cabin: 687；missing_embarked: 2
- 已知缺失、偏差或限制：Age 缺失 177 行、Embarked 缺失 2 行、Cabin 缺失 687 行；这是 1912 年历史记录，不代表现代航运

## 3. 可复现运行

```powershell
# 当前目录
ai-camp-2026-deploy\day-01-prediction

# 安装
python -m pip install -r requirements.txt

# 数据检查
python train.py --check-data

# 主程序
python train.py

# 测试
python -m unittest discover -s tests -v
```

关键预期输出：数据检查 `REAL DATA CHECK PASSED`；测试 `Ran 3 tests ... OK`；主程序写出 `metrics.json` 和 `errors.csv`。报告中的数字与 `metrics.json` 内容一致。

## 4. 基线与候选

### 简单基线

- 方法：多数类基线 `DummyClassifier(strategy="most_frequent")`，把每个测试乘客都预测为"未幸存"（549 人是多数类）
- 为什么足够简单：不学习任何特征，只统计训练集多数类
- 命令：`python train.py`（build_candidate 未实现时运行）
- 结果：accuracy 0.614；precision_survived 0.0；recall_survived 0.0；混淆矩阵 [[137, 0], [86, 0]]——86 名真实幸存者全部被漏判

### 候选方法

- 学生完成的核心改动：`build_candidate` 在现有 preprocessor 后加入 `RandomForestClassifier(n_estimators=100, random_state=42)`
- 保持不变的数据、划分、指标或参数：同一 `train.csv`、同一 25% 留出划分（seed 42、分层）、同一套 sklearn 指标
- 命令：`python train.py`
- 结果：accuracy 0.744；precision_survived 0.684；recall_survived 0.628；f1_survived 0.655；混淆矩阵 [[112, 25], [32, 54]]

| 项目 | 基线 | 候选 | 含义 |
| --- | ---: | ---: | --- |
| accuracy | 0.614 | 0.744 | 整体正确率提升 13 个百分点 |
| recall_survived | 0.0 | 0.628 | 幸存者被漏判比例大幅下降（86 → 32 人） |
| f1_survived | 0.0 | 0.655 | 精召平衡指标显著改善 |

## 5. 一个真实失败案例

- 样本位置/编号：errors.csv 中 `source_row=347`，PassengerId=348
- 真实结果：幸存（true_survived=1）
- 系统输出：预测未幸存（predicted_survived=0）——假阴性
- 可以观察到什么：该乘客是三等舱女性，年龄缺失（Age 为空），SibSp=1、Parch=0，票价 16.1，在 S 港登船
- 说明的限制：年龄缺失被中位数填充后，模型对"三等舱+年龄缺失"组合的识别不可靠；历史记录本身不完整
- 不能证明什么：不能证明"年龄缺失导致该乘客被漏判"，也不能证明该乘客生还的任何原因
- 下一项最小检查：对比不同缺失值填充策略（如按 Pclass 分组填充）下该错误行的预测是否改变

## 6. 智能体与学生工作边界

- 智能体提出/生成/修改了什么：智能体实现/审查了 `build_candidate` 的代码改动，并生成本报告草稿
- 学生怎样核对文件、来源、输出、测试和 diff：逐条运行 README 命令；打开 `metrics.json` 对照数字；用 `git diff` 确认只改了 `train.py` 的 `build_candidate`；阅读 `test_pipeline.py` 确认测试未被修改
- 学生修改或拒绝了什么建议：拒绝改用网格搜索调参（会让测试集失去独立性）；拒绝增加特征工程（超出本日单一改动边界）
- 每名成员能独立解释的代码或证据：`make_split` 的 stratify 分层划分、`preprocessor` 的中位数/最频繁填充、候选模型固定的 `random_state`

## 7. 结论与限制

1. 候选随机森林在 223 行留出测试上 accuracy 从 0.614 提升到 0.744。2. 候选把幸存者召回率从 0.0 提升到 0.628，假阴性从 86 人降到 32 人。3. 两种模型使用完全相同的预处理、划分和指标，比较条件一致。4. 仍有 32 名幸存者被漏判，包括年龄缺失的三等舱女性（如 PassengerId 348），说明模型对信息不完整乘客仍然不可靠。5. 数据限制：177 行年龄缺失、687 行舱位缺失，填充策略是模型选择而非事实。6. 方法限制：随机森林是黑盒，特征重要性不能解释为因果关系。7. 不能用于真实决策：这是 1912 年历史观察分析，不能作为现代救援分配或人员筛选工具。

## 8. 提交复核

- [x] README 从新环境可以开始运行
- [x] 数据检查、测试和主程序重新运行
- [x] 报告数字与保存输出一致
- [x] `presentation.pptx` 在 3 分钟内讲完
- [x] `submission.json` 路径正确
- [x] 无密钥、大数据、私人信息、虚拟环境或缓存
- [ ] GitHub 网页复查并邮件发送 URL（由学生本人完成）
