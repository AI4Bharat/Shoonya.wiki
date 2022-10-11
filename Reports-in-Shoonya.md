# Reports in Shoonya


## Hierarchical Reports 

This section covers the various reports available in Shoonya at various levels.
As of now, the available reports are : 

Report Type    | Supported Levels                       |
:------------- | -------------------------------------: |
Annotator      |  Organization, Workspace, Project      |
Reviewer       |  Organization, Workspace, Project      |

### `Annotator Report`

Field                   | Field Definition                       |
:---------------------- | -------------------------------------: |
`Annotator`             |  |  
`Email`                 |  |  
`Assigned`              |  |  
`Accepted`              |  |  
`Accepted With Changes` |  |  
`Labeled`               |  |  
`To Be Revised`         |  |  
`Unlabeled`             |  |  
`Skipped`               |  |  
`Draft`                 |  |  
`Avg Annotation Time (sec)` |  |  
<img width="1176" alt="image" src="https://user-images.githubusercontent.com/1707796/195051725-e8c43a63-c925-4204-b7b9-4ca9f7f47085.png">


### `Reviewer Report`
Field                   | Field Definition                       |
:---------------------- | -------------------------------------: |
`Reviewer Name`         |  |
`Assigned`              |  |
`Accepted`              |  |
`Accepted With Changes` |  |
`Labeled`               |  |
`To Be Revised`         |  |

<img width="1027" alt="image" src="https://user-images.githubusercontent.com/1707796/195051583-386ee6f4-b3c7-4242-9bc6-2526299df128.png">


***


## Analytic Reports
These are the reports expressed as Charts. 
<br>




Selection Type         | Definitions                    | Options   |
:--------------------- | :----------------------------- | :---------|
**`Analytics Type`**   |  The variation in chart with respect to the number of selected time ranges. <br> In 'Individual', chart for a single time range is displayed. <br> In 'Comparison', two different charts can be compared based on the time ranges selected. Default selection is 'Individual'. | `Individual` <br> `Comparison`
**`Project Type`**   |  Refer to [this link](https://github.com/AI4Bharat/Shoonya/wiki/Project-Types) for the project types |`MonolingualTranslation`,<br>`TranslationEditing`,<br>`SemanticTextualSimilarity`,<br>`ContextualTranslationEditing`,<br>`OCRAnnotation`,<br>`MonolingualCollection`,<br>`SentenceSplitting`,<br>`ContextualSentenceVerification`,<br>`ConversationTranslation`,<br>`ConversationTranslationEditing`<br> |
**`Base Period`**   |  The time range selected for the first plot of the chart. The default selection is **_'Cumalative'_**| `Cumulative` <br> `Yearly` <br> `Monthly` <br> `Weekly`| 
**`Comparison Period`**   |  The time range selected for the second plot of the chart. This is applicable when the analytics type is **_'Comparison'_**.  | `Cumulative` <br> `Yearly` <br> `Monthly` <br> `Weekly`|


### `Progress Analytics`
This chart talks about the completed annotations by language. A sample chart is shown below : 

<img width="1092" alt="image" src="https://user-images.githubusercontent.com/1707796/195048401-aca05c65-0289-4789-bcfb-fcf12086c611.png">

