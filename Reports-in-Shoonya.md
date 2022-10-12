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
`Annotator`             | Username of the annotator |  
`Email`                 | Email of the annotator |  
`Assigned`              | Number of tasks assigned to the annotator |  
`Accepted`              | Number of annotator's tasks under 'Accepted' status |  
`Accepted With Changes` | Number of annotator's tasks under 'Accepted With Changes' status |  
`Labeled`               | Number of annotator's tasks under 'Labeled' status |  
`To Be Revised`         | Number of annotator's tasks under 'To Be Revised' status |  
`Unlabeled`             | Number of annotator's tasks under 'Unlabeled' status |  
`Skipped`               | Number of annotator's tasks under 'Skipped' status |  
`Draft`                 | Number of annotator's tasks under 'Draft' status |  
`Avg Annotation Time (sec)` | The average time (in seconds) taken by the annotator to complete a single annotation |  
<img width="1176" alt="image" src="https://user-images.githubusercontent.com/1707796/195051725-e8c43a63-c925-4204-b7b9-4ca9f7f47085.png">


### `Reviewer Report`
Field                   | Field Definition                       |
:---------------------- | -------------------------------------: |
`Reviewer Name`         | Username of the reviewer |
`Assigned`              | Number of tasks assigned to the reviewer |
`Accepted`              | Number of tasks accepted by the reviewer |
`Accepted With Changes` | Number of tasks which has been accepted by the reviewer after making changes to the annotator's annotation |
`Labeled`               | Number of unreviewed tasks |
`To Be Revised`         | Number of tasks the reviewer has placed under 'To Be Revised' |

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

