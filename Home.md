LINK TO SCREENSHOTS FROM CODE AS WELL AS GITHUB REPOSITORY SCREENSHOT

![](https://github.com/clairendo4/kdm_icp2/tree/main/ICP2_SCREENSHOTS)


LINK TO VIDEO RECORDING
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3e58b064-0a8c-42f9-bdc8-acc30056377e

WHAT I LEARNED IN THIS ICP
Firstly i learned some few libraries like spacy, neuralcoref,'en_core_web_sm', wordnet and how their versions can actually impact the success of your codes. secondly i learned alot about lemmatization,POS tagger, NER ,co-reference resolution and Parsing as these are very important NLP tasks. I did not only learn the theory but was able to perfome some hands on training with these tasks which came in very handy.

ICP DESCRIBTION OF THE TASKS I PERFORMED

1. POS
POS stands for parts of speech tagger which basically means tagging words or tokens with their parts of speech. using spacy , i was able to perfom this task on the text provided in class
2. NER
Named Entity Recognizer was another important task required for this ICP, after producing my tokens and performing POS on them, with the help of  Spacy i was able to classify named entities in a text into pre-defined categories such as organizations, persons and location
3. CO REFERENCE RESOLUTION
this is the task of finding all linguistic expressions also known as mentions in a given text which refers to the same real world entity. with the help of Spacy, neuracloref i was able to create some functions that could locate these expressions
4. PARSING
 for this task, i performed dependency parsing which is basically analyzing the grammatical structure of a sentence based on the dependencies between the words in the sentence. I made use of Spacy for this task
5. LEMMATIZATION
with the help of lemmatization, you can reduce a word to it's lemma also known as it's base word. This was accomplish with the help of wordnetlemmatizer 

CHALLENGES FACED
i faced issues at the level of compatibility between some spacy versions and 'en' version. Because of this i found myself installing different versions and running my code which consumed much of my time but i was able to do some research and get the right library versions and functions to use. i faced this difficulty at the level of resolving co-references