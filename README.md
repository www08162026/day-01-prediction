# D1 泰坦尼克号预测：基线与随机森林候选（student-work 副本）

本仓库是 Day 1 学生工作副本：比较多数类基线与固定随机森林，预测泰坦尼克乘客是否幸存，并打开错误行检查假阴性。

## 数据契约

- 数据所有者/发布者：Kaggle（hesh97）
- 标题：Titanic Dataset (train.csv)
- 原始 URL：https://www.kaggle.com/datasets/hesh97/titanicdataset-traincsv
- 许可：Kaggle 数据集许可，仅限课程用途
- 预期文件：`data/raw/train.csv`（891 行、12 列）
- 使用边界：历史观察数据分析，不是现代救援分配工具，也不能证明某特征导致生存

## 环境与安装

```powershell
python --version        # 预期 Python 3.x
python -m pip install -r requirements.txt
```

## 运行路线（按顺序）

```powershell
# 1. 数据检查（必须先通过，失败就停止）
python train.py --check-data
# 预期：REAL DATA CHECK PASSED
# rows: 891
# survived_counts: {0: 549, 1: 342}
# missing_age: 177 / missing_embarked: 2

# 2. 测试
python -m unittest discover -s tests -v
# 预期：Ran 3 tests ... OK

# 3. 主程序（保存 metrics.json 和 errors.csv）
python train.py
```

## 结果文件

- `metrics.json`：基线（多数类）与候选（随机森林）在 223 行留出测试上的 accuracy、precision、recall、F1 和混淆矩阵
- `errors.csv`：57 行预测错误乘客记录（真实 vs 预测）

## 基线

`DummyClassifier(strategy="most_frequent")`（全部预测"未幸存"）：accuracy 0.614，recall_survived 0.0（86 名幸存者全部漏判）。

## 候选

`build_candidate()`：在既有 preprocessor 后加入 `RandomForestClassifier(n_estimators=100, random_state=42)`。数据、划分（25% 留出、seed 42、分层）、指标均与基线相同。

## 限制

- 不做因果解释，不编造乘客故事，不把历史预测当作现代救援工具；
- 缺失值用中位数/最常见值填充是方法选择，不是乘客事实；
- 报告和 PPT 中的数字都可以由上述命令重新产生。
