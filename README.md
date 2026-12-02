<H3>NAME:R MOUNISH VAMSI KUMAR/H3>
<H3>REGISTER NO.: 212224240096</H3>
<H3>DATE: 02/12/2026</H3>

<H1 Align="center">Project Based Experiment<H1>
  
<H3>Objective:</H3>
To perform sentiment analysis on Facebook posts using the VADER sentiment analyzer and filter only the negative feedback.
  
<H3>Program:</H3>
  
```python
!pip install pandas nltk openpyxl
import pandas as pd
import nltk
from nltk.sentiment.vader import SentimentIntensityAnalyzer

nltk.download('vader_lexicon')

file = "FacebookPosts.xlsx"

xl = pd.ExcelFile(file)
dfs = xl.parse(xl.sheet_names[0])

posts = list(dfs['Timeline'])

sid = SentimentIntensityAnalyzer()

for data in posts:
    ss = sid.polarity_scores(str(data))

    if ss['compound'] < 0:
        print(data)
        print("Negative Score:", ss['compound'])
        print()
```
  
<H3>Output:</H3>
<img width="517" height="736" alt="image" src="https://github.com/user-attachments/assets/94e9b05a-403a-40d4-8b9d-92ff1a79258b" />

<H3>Inference:</H3>
Through this experiment, I learned to perform sentiment analysis on Facebook posts using the VADER sentiment analyzer. I learned how to calculate sentiment scores and filter the posts based on their polarity. The experiment helped me understand how negative feedback can be identified from social media data.
