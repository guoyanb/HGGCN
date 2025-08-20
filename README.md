# 基于异质生物图动态表示学习的药物靶标关系预测 
药物可激活或抑制人体中靶标蛋白质活性发挥作用，药物靶标互作用预测是药物发现和药物重定位中的重要步骤。然而，传统的生物湿实验方法繁琐耗时、代价高，难以满足大数据背景下的药物研发自动化需求，需要开发高效的自动化算法推理并挖掘药物靶标互作用。针对药物和靶标等生物分子的复杂关系，本文融合多源异质图和异质门图卷积设计一种异质生物图动态表示学习方法；首先利用异质图门卷积的门控通道和特征通道自适应建模异质生物图中互作用模式，然后融合增强复杂网络的拓扑结构和语义信息，实现药物与靶标知识表示与药物靶标互作用挖掘。实验结果表明，本文模型性能优于现有的药物靶标互作用预测方法，是一种精准的药物靶标关联预测工具，可以支持复杂生物数据建模和疾病的精准治疗。



# Name                    Version                  
numpy                     1.21.0                  
pandas                    2.0.3                  
python                    3.8.0             
scikit-learn              1.0                
scipy                     1.10.1           
tensorboard               2.12.1           
tensorflow-gpu            2.2.0          

## Run the EEG-DTI model for DTI prediction

### Luo dataset 

    python main_luo_all_networks.py

### Yamanishi dataset 

    python main_yamanashi.py

