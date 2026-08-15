# 第一周 Python 数据分析练习

> 学习周期：2026年6月29日 - 7月5日  
> 目标：熟练掌握 Python 基础、NumPy、Pandas、数据采集与清洗

---

## 📚 项目简介

本项目是我学习 Python 数据分析第一周的代码汇总。从面向对象基础开始，逐步深入到装饰器、生成器、文件读写、API 调用、NumPy 数组操作、Pandas 数据处理，最终完成了一个完整的 GitHub API 数据采集与报表生成项目。

---

## 📁 文件结构说明

| 文件名 | 内容说明 |
| :--- | :--- |
| `周一_面向对象.ipynb` | 定义 `Student` 和 `ArtStudent` 类，演示继承与多态 |
| `周二_装饰器与生成器.ipynb` | 实现 `timer` 和 `logger` 装饰器，以及斐波那契生成器 |
| `周三_JSON与CSV.ipynb` | JSON ↔ CSV 互转，列表与字符串的序列化处理 |
| `周四_requests实战.ipynb` | GET/POST 请求，异常捕获与重试机制 |
| `周五_NumPy基础.ipynb` | `reshape`、`concatenate`、沿轴计算、逻辑索引 |
| `周六_Pandas基础.ipynb` | 泰坦尼克号数据分析：筛选、分组、`pd.cut` 分箱 |
| `周日_综合项目.ipynb` | GitHub 仓库数据采集 + Pandas 分析 + CSV 报表导出 |
| `repo_report.csv` | 周日项目最终生成的仓库报表 |
| `students.json` | 周三练习生成的样例数据（JSON 格式） |
| `students.csv` | 周三练习生成的样例数据（CSV 格式） |
| `matrix.npy` | 周五练习生成的 NumPy 数组二进制文件 |

---

## 🛠️ 运行环境

- Python 3.8+
- Jupyter Notebook 或 Jupyter Lab
- 依赖库（一键安装）：

```bash
pip install numpy pandas requests
```

---

## 🚀 如何运行

1. 克隆本仓库到本地：
   ```bash
   git clone https://github.com/wzhiming32-netizen/python-practice.git
   ```
2. 进入项目目录，启动 Jupyter Notebook：
   ```bash
   cd python-practice
   jupyter notebook
   ```
3. 按日期顺序（周一 → 周日）依次运行各个 `.ipynb` 文件。

---

## 💡 关键知识点总结

- **`axis` 理解**：`axis=0` 是纵向（跨行），`axis=1` 是横向（跨列）
- **Pandas 筛选**：多条件必须用 `&`，且每个条件带括号 `(条件1) & (条件2)`
- **时区处理**：API 时间字符串用 `pd.to_datetime(..., utc=True)` 统一为 UTC
- **异常处理**：`try...except` 分层捕获（`HTTPError` → `ConnectionError` → `RequestException`）
- **装饰器**：用 `@wraps` 保留原函数元信息，避免 `__name__` 被覆盖
- **生成器**：用 `yield` 惰性生成数据，节省内存

---

## 📌 备注

- GitHub API **未认证时每小时限 60 次请求**。如周日项目获取不到数据，可等一小时再试，或替换 `octocat` 为自己的用户名。
- 所有练习均在 **Anaconda 环境**中测试通过。
- 本仓库仅为个人学习记录，欢迎交流指正。

---

## 📬 联系

- GitHub：[https://github.com/wzhiming32-netizen]

---

## 📄 许可证

本项目仅供学习使用。