### Welcome to the oire-report-generation wiki!

The oire-report-generation project uses `R`, LaTeX, and will soon include Visual Basic / docx macros. In specific, the project makes great use of the `R` package Knitr to programmatically create reports from Qualtrics survey data. 

A walkthrough of the process: 

1. Source Files
We'll start with the [CSV response file](https://www.qualtrics.com/university/researchsuite/reporting/download-data/downloading-survey-data/) and [QSF survey file](https://www.qualtrics.com/university/researchsuite/advanced-building/advanced-options-drop-down/import-and-export-surveys/) from Qualtrics. 
In `code/header.R` we load up some libraries and read in these files to the variables `survey` and `responses`

2. Questions List
Next, from the survey we have to parse out just the questions of the survey, without any of the extra survey elements (like default response sets, survey flow, and other kinds of objects). `code/questions.R` creates the list of questions, named `questions`. 

3. Trashing Questions
It turns out that not all questions are created equal -- those in the trash should not be included in the report. 
There is a trash block in the `survey` that contains in its payload a list of trash elements 
`code/delete_trash_questions.R` deletes all the trash questions from the `questions` list.

4. Responses
Responses need to be linked to their corresponding questions. `code/link_responses_to_questions.R` links the responses to their corresponding questions. 

5. Stripping Question HTML
TODO: Questions are formatted with HTML in Qualtrics, so the formatting needs to be stripped from them before the question text can be used in the report.

6. Question Result Generation
TODO: Each question's results must be generated and attached to the question. The results are the main content of the report, the tables which tell the reader how many times each choice was chosen, and similar values. 

7. Question Templating
TODO: Each question type needs a template where a question and its corresponding results can be dropped into to get a LaTeX chunk ready to be included in the report. These should be a couple lines of LaTeX with spaces designated for each of the parts of the question and its results.

8. Document Templating
TODO: The shell of the document needs to be created in LaTeX (with headers, footers, formatting, etc) set up so that each question can be dropped in. This should be a LaTeX document with "holes" where the questions and survey-specific information can go. 

9. Document Building
TODO: Each of the questions will need to be "templated," as in translated into a LaTeX chunk that can be added to the document. Then the document shell can be filled in with each question chunk, looping through the questions adding them to the document. Knitr will be used here to create the final LaTeX document. 

10. LaTeX to Word Conversion
TODO: Most likely Pandoc will take care of this, but we'll have to see what the best options are when we get there. 

11. Word Formatting**
TODO: The report will need some beautification at the end. Macros and scripts should take care of things like formatting the document with the right aesthetics, and applying the right styles to different components. 


Hopefully this gives some insight to the direction of the project.