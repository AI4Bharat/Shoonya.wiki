# Project Types
Shoonya currently supports Contextual Sentence Verification and Contextual Translation Editing projects. 
Every project has a set of tasks which have to be annotated. 

## `Contextual Sentence Verification`
This project type is used for verifying if a given sentence is clean, grammatically correct and doesn't have any errors. The context from which this sentence has been taken will also be shown. The annotator will be given the option to make edits to the given sentence as well. They can correct the sentence and then update the quality status accordingly. The cleaned sentence can be used for further annotation projects. The various quality statuses that can be assigned to a sentence are: Clean, Profane, Difficult vocabulary, Ambiguous sentence, Context incomplete, Corrupt. 

<br>

## `Contextual Translation Editing`
This project type is used for translating a given sentence in a language to another language. The context from which this sentence has been taken will also be shown in the source language. The machine translation will also be shown. The annotator can either make edits to the given machine translation to correct it or add a new translation altogether. 

<br>

## `Semantic Textual Similarity`
This project type is used for rating a given translation of a sentence from one language to another language. The annotators will have to rate the given translation-pairs on a 6-point scale (integer scores from 0-5).
See table-1 here for example: https://aclanthology.org/S16-1081.pdf