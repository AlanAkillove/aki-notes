# 轻量实践

每个练习只验证一个具体问题。适合算法实现、数学数值验证、PyTorch 最小示例、模型关键机制、小规模性能测试、单元测试和可复现的教学实验。

生产项目和大型科研工程另建仓库。数据集、权重、虚拟环境和大量日志留在库外。沿用现有 Python 或 Conda 环境，未经要求不安装 PyTorch、CUDA、Jupyter 等依赖。

以下仅示意未来布局，README 中写明问题、运行命令与判定标准。

```text
97-Labs/
    attention/
        README.md
        attention.py
        test_attention.py
```

文件实际存在后，可在一级主题目录的笔记中写 `[实现](../97-Labs/attention/attention.py)`，在实验 README 中写 `[原理](../../06-LLM/注意力.md)`。
