# Natural-Language-Processing_Homework1
# Harshitha Thumati
# Student Id: 700786745

Q5.1 A Naïve Space-Based Tokenization

text = """Natural language processing helps computers understand human language and emotions,
but tokenization can be challenging in real-world applications."""

naive_tokens = text.split()  # Naïve tokenization using space split

print("Naïve Tokens:")
for token in naive_tokens:
    print(token)


Q5.1 B Manual Token Correction

# Manually corrected tokens after linguistic inspection
manual_tokens = [
    'Natural', 'language', 'processing', 'helps', 'computers', 'understand',
    'human', 'language', 'and', 'emotions',
    'but', 'tokenization', 'can', 'be', 'challenging',
    'in', 'real', 'world', 'applications'
]

print("\nManually Corrected Tokens:")
for token in manual_tokens:
    print(token)


Q5.2 Tokenization using NLTK

import nltk
from nltk.tokenize import word_tokenize

nltk.download('punkt')  # Download tokenizer data (run once)

tool_tokens = word_tokenize(text)

print("\nNLTK Tokens:")
for token in tool_tokens:
    print(token)


Q5.3 Multiword Expressions (MWEs)

Examples:
Natural language processing  
Real world  
Machine learning  


Q5.4 Reflection

Tokenization is difficult because punctuation and compound words create ambiguity.  
NLP tools handle tokenization better than simple space-based methods.


5.1 A: Explanation:
.split() separates text only at spaces.  
Punctuation stays attached to words (applications.).  
Hyphenated words remain combined (real-world).  
This approach is fast but linguistically weak.


5.1 B: Explanation:
Punctuation marks (. ,) are removed.  
real-world is split into two meaningful tokens.  
Manual tokenization improves semantic clarity.  
This version is more accurate than naïve tokenization.


5.2: Explanation:
NLTK separates punctuation into tokens.  
Splits text using language-specific rules.  
Designed for grammatical analysis.  
Output differs from manual tokens.
