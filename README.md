The primary goal of this project is to assess the impact and effectiveness of partial layer 
freezing in a pre-trained transformer-based language model specifically, DistilBERT when 
applied to the task of Part-of-Speech (PoS) tagging. Transformer models like DistilBERT 
are known for their strong performance in various Natural Language Processing (NLP) 
tasks, but fine-tuning them entirely can be computationally expensive and may risk 
overfitting, especially on smaller datasets.
This study explores whether freezing the lower (earlier) layers of the transformer thereby 
preserving their pre-trained syntactic and morphological knowledge can retain high tagging 
accuracy while reducing computational load and training time. To investigate this, two 
model variants were implemented and compared:
A baseline model, where the full transformer is fine-tuned end-to-end on the PoS tagging 
task.
