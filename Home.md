2. Recommend

* Word2Vec
my/firebase/Keybert/W2V_calculate_include.py

1. Guide
> install konlpy and soynlp
!pip3 install konlpy
!pip3 install soynlp
> import
from soynlp.tokenizer import RegexTokenizer
from gensim.models import word2vec
import re
import pandas as pd
import warnings
warnings.filterwarnings(action='ignore')
> Setting Category
category = ['옷', '음악', '게임', '강아지']
insert categories what you want here

2. Dataset
> 주제별 텍스트 일상 대화 데이터([출처])
3.