#### 引言
- 当前LLM模型火出天际，但是做事还是需要脚踏实地。
- 此文只是日常学习LLM，顺手整理所得。

#### 当前LLM模型梳理
![Snipaste_2023-04-11_11-27-59](https://user-images.githubusercontent.com/28639377/231049001-f026c9ee-c2e1-4c01-bba1-070172db2010.png)
- 图

#### 羊驼家族
- LLaMA (Meta)
    - 缺乏指令微调
- Alpaca (斯坦福)
    - 由Meta的LLaMA 7B微调而来，52k数据，性能约等于GPT-3.5
    - 由**Self-Instruct: Aligning Language Model with Self Generated Instructions**论文启发，使用现有强语言模型自动生成指令数据
- Vicuna (UC伯克利、卡内基梅隆大学、斯坦福大学和加州大学圣地亚哥分校)
    - 与GPT-4性能相匹配的LLaMA微调版本， 130亿参数
    - 通过在ShareGPT收集用户共享对话对LLaMA进行微调而来