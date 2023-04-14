2. Recommend

* Word2Vec
my/firebase/functions.py

1. Guide
> install konlpy and soynlp

"
!pip3 install konlpy
!pip3 install soynlp
"

2. Dataset
> 주제별 텍스트 일상 대화 데이터([출처])

3. Training Dataset
> import

"
from soynlp.tokenizer import RegexTokenizer
from gensim.models import word2vec
import re
import pandas as pd
"

4. Documentation
> import

"
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.feature_extraction.text import CountVectorizer
import random
import warnings
warnings.filterwarnings(action='ignore')
"

> Setting Category

"
category = ['옷', '음악', '게임', '강아지']
"
insert categories what you want here

> How to works

First. Cut the keywords that get from Keybert into spaces.
Second. Check the words in the trained model.
Third. "max_score = 0.79999" Set the minimum score that considered similarity between the word and the category. The higher score has more similarity.
Fourth. Calculate similarity using Word2Vec.
Finally. It returns the one word that has the highest similarity of user's keywords