Assignment 2 Outputs



\[nltk\_data] Downloading package punkt to

\[nltk\_data]     C:\\Users\\ASUS\\AppData\\Roaming\\nltk\_data...

\[nltk\_data]   Package punkt is already up-to-date!

\[nltk\_data] Downloading package maxent\_ne\_chunker to

\[nltk\_data]     C:\\Users\\ASUS\\AppData\\Roaming\\nltk\_data...

\[nltk\_data]   Package maxent\_ne\_chunker is already up-to-date!

\[nltk\_data] Downloading package maxent\_ne\_chunker\_tab to

\[nltk\_data]     C:\\Users\\ASUS\\AppData\\Roaming\\nltk\_data...

\[nltk\_data]   Package maxent\_ne\_chunker\_tab is already up-to-date!

\[nltk\_data] Downloading package words to

\[nltk\_data]     C:\\Users\\ASUS\\AppData\\Roaming\\nltk\_data...

\[nltk\_data]   Package words is already up-to-date!

True





**#Task 1 Output:**



Result of sentence tokenization: \['AI']

Sentence count is: 1

Result of word tokenization: \['AI']

Word\_count is: 1

Average word per sentence is: 1.0

Table:    Sentence Count  Word Count  Average Words per Sentence

0               1           1                         1.0



**#Task 2 Output:**



Removed Stopwords:

&nbsp;\['is', 'the', 'is', 'in', 'to', 'in', 'and', 'and', 'are', 'as', 'and', 'are', 'in']



Filtered Words:

&nbsp;\['Natural', 'Language', 'Processing', 'transforming', 'industries', 'across', 'world', 'Rohit', 'training', 'students', 'Skill', 'Share', 'become', 'experts', 'Machine', 'Learning', 'Deep', 'Learning', 'AI', 'Hyderabad', 'Trivandrum', 'emerging', 'strong', 'technology', 'hubs', 'Many', 'companies', 'like', 'Google', 'Microsoft', 'Amazon', 'investing', 'heavily', 'AI', 'research']



Percentage of Words Removed:  27.08 %



**#Task 3 Output:**



Porter stems: \['natur', 'languag', 'process', 'transform', 'industri', 'across', 'world', 'rohit', 'train', 'student', 'skill', 'share', 'becom', 'expert', 'machin', 'learn', 'deep', 'learn', 'ai', 'hyderabad', 'trivandrum', 'emerg', 'strong', 'technolog', 'hub', 'mani', 'compani', 'like', 'googl', 'microsoft', 'amazon', 'invest', 'heavili', 'ai', 'research']

Snowball stems: \['natur', 'languag', 'process', 'transform', 'industri', 'across', 'world', 'rohit', 'train', 'student', 'skill', 'share', 'becom', 'expert', 'machin', 'learn', 'deep', 'learn', 'ai', 'hyderabad', 'trivandrum', 'emerg', 'strong', 'technolog', 'hub', 'mani', 'compani', 'like', 'googl', 'microsoft', 'amazon', 'invest', 'heavili', 'ai', 'research']

&nbsp;           Word Porter Stem Snowball Stem

0        Natural       natur         natur

1       Language     languag       languag

2     Processing     process       process

3   transforming   transform     transform

4     industries    industri      industri

5         across      across        across

6          world       world         world

7          Rohit       rohit         rohit

8       training       train         train

9       students     student       student

10         Skill       skill         skill

11         Share       share         share

12        become       becom         becom

13       experts      expert        expert

14       Machine      machin        machin

15      Learning       learn         learn

16          Deep        deep          deep

17      Learning       learn         learn

18            AI          ai            ai

19     Hyderabad   hyderabad     hyderabad

20    Trivandrum  trivandrum    trivandrum

21      emerging       emerg         emerg

22        strong      strong        strong

23    technology   technolog     technolog

24          hubs         hub           hub

25          Many        mani          mani

26     companies     compani       compani

27          like        like          like

28        Google       googl         googl

29     Microsoft   microsoft     microsoft

30        Amazon      amazon        amazon

31     investing      invest        invest

32       heavily     heavili       heavili

33            AI          ai            ai

34      research    research      research



**#Task 4 Output:**



Lemmatized words: \['Natural', 'Language', 'Processing', 'transforming', 'industry', 'across', 'world', 'Rohit', 'training', 'student', 'Skill', 'Share', 'become', 'expert', 'Machine', 'Learning', 'Deep', 'Learning', 'AI', 'Hyderabad', 'Trivandrum', 'emerging', 'strong', 'technology', 'hub', 'Many', 'company', 'like', 'Google', 'Microsoft', 'Amazon', 'investing', 'heavily', 'AI', 'research']

Filtered Words:

&nbsp;\['Natural', 'Language', 'Processing', 'transforming', 'industries', 'across', 'world', 'Rohit', 'training', 'students', 'Skill', 'Share', 'become', 'experts', 'Machine', 'Learning', 'Deep', 'Learning', 'AI', 'Hyderabad', 'Trivandrum', 'emerging', 'strong', 'technology', 'hubs', 'Many', 'companies', 'like', 'Google', 'Microsoft', 'Amazon', 'investing', 'heavily', 'AI', 'research']



Basic Lemmatized Words:

&nbsp;\['Natural', 'Language', 'Processing', 'transforming', 'industry', 'across', 'world', 'Rohit', 'training', 'student', 'Skill', 'Share', 'become', 'expert', 'Machine', 'Learning', 'Deep', 'Learning', 'AI', 'Hyderabad', 'Trivandrum', 'emerging', 'strong', 'technology', 'hub', 'Many', 'company', 'like', 'Google', 'Microsoft', 'Amazon', 'investing', 'heavily', 'AI', 'research']



POS-aware Lemmatized Words:

&nbsp;\['Natural', 'Language', 'Processing', 'be', 'transform', 'industry', 'across', 'the', 'world', '.', 'Rohit', 'be', 'train', 'student', 'in', 'Skill', 'Share', 'to', 'become', 'expert', 'in', 'Machine', 'Learning', ',', 'Deep', 'Learning', ',', 'and', 'AI', '.', 'Hyderabad', 'and', 'Trivandrum', 'be', 'emerge', 'a', 'strong', 'technology', 'hub', '.', 'Many', 'company', 'like', 'Google', ',', 'Microsoft', ',', 'and', 'Amazon', 'be', 'invest', 'heavily', 'in', 'AI', 'research', '.']



'Stemming is a rule-based process that cuts off word endings without understanding the context, often producing non-meaningful words such as “technolog” or “invest”.Lemmatization, on the other hand, uses vocabulary and grammar to return real dictionary words such as “technology” or “investing”.POS-aware lemmatization further improves accuracy by using the part-of-speech tag of each word.Stemming is faster because it follows simple rules, but less accurate.Lemmatization is slower but produces cleaner and more meaningful results, which are better for NLP models.Overall, lemmatization is preferred when accuracy and linguistic correctness are important.'



**#Task 5 Output:**



POS tags: \[('Natural', 'JJ'), ('Language', 'NNP'), ('Processing', 'NNP'), ('is', 'VBZ'), ('transforming', 'VBG'), ('industries', 'NNS'), ('across', 'IN'), ('the', 'DT'), ('world', 'NN'), ('Rohit', 'NNP'), ('is', 'VBZ'), ('training', 'VBG'), ('students', 'NNS'), ('in', 'IN'), ('Skill', 'NNP'), ('Share', 'NNP'), ('to', 'TO'), ('become', 'VB'), ('experts', 'NNS'), ('in', 'IN'), ('Machine', 'NNP'), ('Learning', 'NNP'), ('Deep', 'NNP'), ('Learning', 'NNP'), ('and', 'CC'), ('AI', 'NNP'), ('Hyderabad', 'NNP'), ('and', 'CC'), ('Trivandrum', 'NNP'), ('are', 'VBP'), ('emerging', 'VBG'), ('as', 'IN'), ('strong', 'JJ'), ('technology', 'NN'), ('hubs', 'NNS'), ('Many', 'JJ'), ('companies', 'NNS'), ('like', 'IN'), ('Google', 'NNP'), ('Microsoft', 'NNP'), ('and', 'CC'), ('Amazon', 'NNP'), ('are', 'VBP'), ('investing', 'VBG'), ('heavily', 'RB'), ('in', 'IN'), ('AI', 'NNP'), ('research', 'NN')]



POS Category Counts:



&nbsp;      Nouns  Verbs  Adjectives  Adverbs

Count     24      9           3        1



**#Task 6 Output:**



PERSON: \['Rohit', 'Deep Learning', 'Hyderabad', 'Google', 'Microsoft']

ORGANIZATION: \['AI']

GPE: \['Skill', 'Machine', 'Amazon', 'AI']

DATE: \[]

spaCy Named Entities:



AI --> GPE



**#Task 7 Output:**



Summary Report



In Week 2, I learned the most important text preprocessing techniques used in NLP.

I understood how tokenization breaks text into sentences and words for easier analysis.

Stopword removal helps reduce noise by removing common words that do not add meaning.

Stemming and lemmatization taught me how to normalize words into their root forms.

POS tagging helped identify the grammatical role of each word in a sentence.

NER introduced me to the extraction of real-world entities like names, companies, and places.



These techniques are widely used in real-world applications such as virtual assistants,

AI chatbots, document classification, resume screening systems, and content analysis tools.

They make it possible for computers to extract meaning from natural language.



Text preprocessing is critical because raw text is messy and unstructured.

Cleaning and transforming the text improves model accuracy, reduces complexity,

and ensures that machine learning models learn meaningful patterns instead of noise.

