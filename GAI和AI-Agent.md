# 生成式AI
参考学习材料： 李宏毅Introduction to Generative AI 2024 Spring https://speech.ee.ntu.edu.tw/~hylee/genai/2024-spring.php
动手实践生成式人工智能 可参考 https://blog.csdn.net/carrottwo/article/details/141072754
# AI Agent
参考学习材料：李宏毅生成式人工智能课程 https://speech.ee.ntu.edu.tw/~hylee/ml/2025-spring.php
注意：模型本身没有被训练。
## Agent能力
### 根据经验调整行为
### 使用工具
### 实现规划
理论依据，tree_search , 俗语 脑补

## 参考论文
### User Behavior Simulation with Large Language Model based Agents
* 论文：https://arxiv.org/pdf/2306.02552
* 项目仓库: https://github.com/RUC-GSAI/YuLan-Rec
### A Survey on LLM-based Autonomous Agents: 
* 论文：https://arxiv.org/pdf/2308.11432
* 参考文献仓库：https://github.com/Paitesanshi/LLM-Agent-Survey 
### Large Language Model Agent: A Survey on Methodology, Applications and Challenges 
* ![Comprehensive LLM Agent Research Collection](https://github.com/luo-junyu/Awesome-Agent-Papers/raw/main/figs/fig-overview-agent-survey.png)
* 论文：https://arxiv.org/pdf/2503.21460 
* 项目仓库： [https://github.com/luo-junyu/Awesome-Agent-Papers](https://github.com/luo-junyu/Awesome-Agent-Papers)

### Advanced and challenges in foundation agents  
* “本综述提供了一个全面的视角，将智能体置于一种模块化、类脑启发式的架构之中，融合了认知科学、神经科学与计算研究的核心原理。” 具体介绍可参考 https://mp.weixin.qq.com/s/WSqAmRV_Rla0Wv7JajysAg
`第一部分，我们探讨智能体的模块化基础，系统性地将其认知、感知与执行模块映射到人脑的功能结构上，并详细解析诸如记忆、世界建模、奖励处理以及类情感系统等关键组成部分。`
`第二部分，我们聚焦于智能体的自我增强与适应性进化机制，研究其如何通过自动优化范式实现能力的自主提升、对动态环境的适应与持续学习，涵盖新兴的AutoML技术与LLM驱动的优化策略。`
`第三部分，我们考察协作式与进化式多智能体系统，探索由智能体间的交互、合作与社会结构所涌现出的集体智能，并指出其中与人类社会行为的诸多相似之处。`
`第四部分，我们讨论构建安全、可靠与有益的人工智能系统的紧迫性，强调内在与外在安全威胁、伦理对齐、系统鲁棒性以及实际可行的风险缓解策略，从而实现可信赖的现实部署。`
`通过融合模块化AI架构与多学科的研究洞见，本综述明确了关键的研究空白、挑战与机遇，旨在激发技术创新，推动技术进步与社会福祉的有机结合。`
* 论文：https://arxiv.org/pdf/2504.01990
* 项目仓库：https://github.com/FoundationAgents/awesome-foundation-agents
## 参考代码
以下来自 https://speech.ee.ntu.edu.tw/~hylee/ml/2025-spring.php
* AI Agent1 -- RAG https://www.kaggle.com/code/u0ulin/ml2025-homework-1
* AI Agent2 https://www.kaggle.com/code/yuxianglin032/ml2025spring-hw2-public
* Understand Transformer https://colab.research.google.com/drive/1Ku_p27ml8QJ-Rd7FilZQvDA9axe68V7o
* Training Transformer https://colab.research.google.com/drive/14OYqI7qJs0-4PTPZ87qnlmybtP8_5G3H
* Fine tune is powerful https://colab.research.google.com/drive/1XTLX9o2QveOs71-njzw2ZLNcz7RIDhyX

## 参考书籍
* 大语言模型基础与应用、大语言模型微调与部署、大语言模型应用实战[（加）路易斯-弗朗索瓦·布沙尔](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%EF%BC%88%E5%8A%A0%EF%BC%89%E8%B7%AF%E6%98%93%E6%96%AF-%E5%BC%97%E6%9C%97%E7%B4%A2%E7%93%A6%C2%B7%E5%B8%83%E6%B2%99%E5%B0%94) 、 [（英）路易·彼得斯](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%EF%BC%88%E8%8B%B1%EF%BC%89%E8%B7%AF%E6%98%93%C2%B7%E5%BD%BC%E5%BE%97%E6%96%AF) 等  著  [孟二利](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%E5%AD%9F%E4%BA%8C%E5%88%A9) 、 [鲁骁](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%E9%B2%81%E9%AA%81) 、 [刘春晓](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%E5%88%98%E6%98%A5%E6%99%93) 、 [王斌](https://search-e.jd.com/searchDigitalBook?ajaxSearch=0&key=%E7%8E%8B%E6%96%8C) 等  译

## 相关工具
### 工具比较
https://github.com/langgenius/dify#feature-comparison