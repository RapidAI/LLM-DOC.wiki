#### 引言
- 当前LLM模型火出天际，但是做事还是需要脚踏实地。
- 此文只是日常学习LLM，顺手整理所得。

#### 当前LLM模型梳理
- 图来源： [A Survey of Large Language Models](https://arxiv.org/pdf/2303.18223)
<img src="https://user-images.githubusercontent.com/28639377/231049001-f026c9ee-c2e1-4c01-bba1-070172db2010.png" alt="img" style="zoom:30%;"/>

#### 羊驼家族
- LLaMA (Meta)
    - 缺乏指令微调
- Alpaca (斯坦福)
    - 由Meta的LLaMA 7B微调而来，52k数据，性能约等于GPT-3.5
    - 由**Self-Instruct: Aligning Language Model with Self Generated Instructions**论文启发，使用现有强语言模型自动生成指令数据
- Vicuna (UC伯克利、卡内基梅隆大学、斯坦福大学和加州大学圣地亚哥分校)
    - 与GPT-4性能相匹配的LLaMA微调版本， 130亿参数
    - 通过在ShareGPT收集用户共享对话对LLaMA进行微调而来，在超过90%的情况下，实现了与Bard和ChatGPT相匹配的能力

    ![image](https://user-images.githubusercontent.com/28639377/231079505-74435178-f15c-41a1-9d4e-cb8537291496.png)
    - 训练流程：
    ```mermaid
    flowchart LR
    A(ShareGPT收集70k对话数据) --> B("优化Aplaca训练脚本，处理多轮对话和长序列问题") --> C("PyTorch FSDP 8个A100 一天训练") 
    C --> D("质量评估，80个问题，用GPT-4对模型输出进行评价")
    ```
- 三者之间汇总对比
   ![image](https://user-images.githubusercontent.com/28639377/231081110-c3fd8574-401a-4416-9c60-c9a23ce7bdae.png)
- Koala(UC伯克利 AI Research Institute（BAIR）)
   - 使用网络获取的高质量数据进行训练，可以有效地回答各种用户的查询，比Alpaca更受欢迎，至少在一半的情况下与ChatGPT的效果不相上下
   - 得出有效结论：**正确的数据可以显著改善规模更小的开源模型**
   - 研究人员专注于收集一个小型的高质量数据集，包括ChatGPT蒸馏数据、开源数据等







