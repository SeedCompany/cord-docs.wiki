This page offers a guide to the new PnP extraction validation feature in Cord Field. After uploading the initial planning spreadsheet or a quarterly progress report to the Planning Spreadsheet card or the Quarterly Reports card, Cord Field will log any errors detected during the extraction process. A red error icon will appear, displaying a badge that shows the number of errors found during the upload. Separate tabs will present issues related to the "Planning" and "Progress" sections of your PnP.


<img width="578" alt="PnP Validation 1" src="https://github.com/user-attachments/assets/623041ee-2ef8-447e-90d7-1cf679542b97">


# <img width="33" alt="Error" src="https://github.com/user-attachments/assets/d519920d-1ec5-4702-af1e-f17b7a815421"> Errors


## 1. Mismatch between the planned scripture in "My Notes" column and the number of verses to translate

<img width="766" alt="Mismatch MyNotes" src="https://github.com/user-attachments/assets/55a81fdc-9744-47f1-8804-2b30fd2382a4">

**Description:** The total verse count in the scripture range listed in the "My Notes" column does not match the total verse count in the "Lifetime Verses to Translate" column. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Matthew 1 verse count (1)](https://github.com/user-attachments/assets/a2960cb4-6261-4eeb-970e-f3b5c8f443ab)

**Why fix It:** Cord Field is unable to process and upload goals if there is a discrepancy in verse counts. Consequently, accurate progress data for the language will not be reflected in Cord Field or in downstream reports, such as investor reports, velocity tracking reports, or other DOMO cards.

**How to Fix:** Please verify that the number of "Lifetime Verses to Translate" corresponds with the total number of verses in the scripture range noted in the "My Notes" column. After making any necessary corrections, update and save your document, then re-upload it to the Planning Spreadsheet card in Cord.


## 2. Mismatch between the planned scripture in Books or Scripture Reference column and the number of verses to translate
<img width="666" alt="Mismatch Verses to translate" src="https://github.com/user-attachments/assets/4d72975e-6340-4bcc-9e77-05c67bd8d3fc">

**Description:** The total number of verses in the scripture range listed in the "Books" (written projects) or "Scripture Reference" (OBS projects) column does not match the total verse count shown in the "Number of Verses to Translate" column. For OBS projects, the PnP automatically calculates the number of verses displayed in the "# of Verses" column. However, if the FPM overrides that number incorrectly, Cord will generate an error. For written projects involving the Luke and Genesis selections, the number of verses in the "Lifetime Verses to Translate" column must exactly match the number of verses in the book listed in the "Books" column. Otherwise, Cord will generate the error.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Screenshot 2024-10-31 at 4 12 16 PM](https://github.com/user-attachments/assets/391b06ef-becc-4415-ad99-be2fc771ef7c)

<img width="776" alt="Screenshot 2024-12-03 at 16 46 21" src="https://github.com/user-attachments/assets/7d8d2426-9a26-400f-9c3c-eb3f405fcaa9">


**Why fix It:** Cord Field cannot process and upload goals when there are discrepancies in verse counts. As a result, Cord will not extract the goals and accurate progress data for the language will not be reflected in Cord Field or in downstream reports, such as investor reports, velocity tracking reports, or other DOMO cards.

**How to Fix**: For projects that break out the individual chapters of Luke on separate lines, or for projects that break out Genesis into ten-chapter chunks on separate lines, please make sure that the total number of "Lifetime Verses to Translate" corresponds with the number of verses specified in the “Verses in Book” column. After making the necessary corrections, update and save your document, and then re-upload it to the Planning Spreadsheet card in Cord.

## 3. Step Header Label is Non Standard  
<img width="317" alt="Step headers are non standard" src="https://github.com/user-attachments/assets/b5b1dedf-1495-4285-8c1b-d74059b57683">


**Description:** The step headers of the PnP were changed to labels that are not accepted by Cord Field. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="787" alt="Step Header example" src="https://github.com/user-attachments/assets/cb37c852-3392-4ac1-b21e-b99ef6fd914c">
<br><br> 

**Why fix It:** Changing the step headers can prevent your goals from being properly extracted when you upload them to the Planning Spreadsheet card. Additionally, it may hinder the tracking of progress for these goals when you upload your PnP to the Quarterly Reports card. Consequently, this can impact downstream reports, such as those for investors, tracking velocity, or other DOMO cards.

**How to Fix:** Please review and correct the step headers in the planning tab to align with the approved labels for the desired approach below. After making the necessary corrections, save the document and re-upload it to the Planning Spreadsheet and Quarterly Reports cards. 

**Methodology Steps for Written and Visual Approaches:** 

<img width="439" alt="Written Visual" src="https://github.com/user-attachments/assets/863ba161-d900-4503-8de6-191ab3c08982">


**Methodology Steps for Oral Translation Approach:** 

<img width="483" alt="Oral Translation Steps" src="https://github.com/user-attachments/assets/beac414d-820c-4e0d-a02f-e6d5a1bc8698">


**Methodology Steps for Oral Stories Approach:**

<img width="351" alt="Oral Stories Steps" src="https://github.com/user-attachments/assets/07926478-57bc-4413-bdc1-03ab13aee868">
<br><br> 

For more information on Approaches and Methodologies, visit the [Approaches & Methodologies](https://github.com/SeedCompany/cord-docs/wiki/Approaches-&-Methodologies) page.

## 4. The verses to translate exceeds total verses in book

![Verses to Translate Exceed](https://github.com/user-attachments/assets/464238a5-6ef2-41c5-ba25-a176a64a8dab)

**Description:** The total verse count in the "verses to translate" column exceeds the total verse count found in the "Books" column. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Screenshot 2024-10-31 at 5 30 55 PM](https://github.com/user-attachments/assets/3988e07f-aa03-407d-99b2-b0ee601746b9)

**Why fix It:** Cord Field will not process or upload goals that have mismatched verse counts. Consequently, accurate progress data for the language will not be reflected in Cord Field or in downstream reports, including investor reports, velocity tracking reports, and other DOMO cards.

**How to Fix**: Please ensure that the number of "Lifetime Verses to Translate" is less than or equal to the number of verses listed in the "Verses in Book" column. After making the necessary corrections, update and save your document, then re-upload it to the Planning Spreadsheet card.


## 5. Step(s) of goal(s) are planned to be complete **after** this project's fiscal years

![After Fiscal Year](https://github.com/user-attachments/assets/be834183-8f33-4c9d-88cf-712905a2d35f)

**Description:** One or more of your goals are scheduled to be completed after the project's fiscal year. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="753" alt="Plan to complete after FY" src="https://github.com/user-attachments/assets/e3ce498c-da3b-4080-94ea-76ee8038901d">

![Screenshot 2024-11-01 at 09 20 20](https://github.com/user-attachments/assets/01a8b3cd-d51b-4c62-a521-3beabff507c3)
*Notice that the "Justin Stanford Check" step was not extracted because it is not a standard step header.

**Why fix It:** If a goal is incorrectly scheduled for completion after the fiscal year, Cord will not extract the "Completed" step. This will impact the extraction of progress data for the language, which in turn will affect all related downstream reports.

**How to Fix:** In the Planning tab of your PnP, please review the goals and ensure they are scheduled for completion within the project's fiscal years. After making any necessary updates, be sure to save the changes. In Cord Field, manually delete any affected goals. Once you have completed these steps, re-upload the revised PnP to the Planning Spreadsheet card.

## 6. Step(s) of goal(s) are marked complete **after** this project's date range
![After date range](https://github.com/user-attachments/assets/89546cc4-c4ab-4c1a-ae60-7c8a1b928bd9)

**Description:** One or more goals are incorrectly marked in the Progress tab to be completed after the specified date range of the project. 

**Where:** Progress tab (PnP) | Quarterly Reports card (Cord)

<img width="594" alt="Date Range 1" src="https://github.com/user-attachments/assets/46ce45ee-433b-45ba-abe6-5f04500b8296">
<img width="753" alt="Date Range 2" src="https://github.com/user-attachments/assets/b6eaf436-5fbd-4c05-a0b1-13cf94df543e">

**Why fix It:** As a result, Cord will not extract progress for the goals that are labeled as "Completed" beyond the designated date range. This will impact the extraction of progress data for the language, which in turn will affect all related downstream reports.

**How to Fix:** In the Progress tab of your PnP, please review the goals and ensure they are marked to be completed within the project's date range. After making any necessary updates, save your document and re-upload it to the Quarterly Reports card in Cord.

## 7. Unable to distinguish goal row to goal in CORD
![Unable to distinguish Goal row](https://github.com/user-attachments/assets/00d1f63b-b721-461a-9c02-13704fe0d036)


**Description:** The goals that are in Cord for this language do not exactly match the goals that are in the PnP. Things that could be causing this: Cord has a goal that the PnP does not have; the PnP has broken up a single book across multiple lines, but Cord has not;  two or more goals on the planning tab refer to the same book and have the same number of lifetime verses to translate, but no Scripture references are provided to distinguish them; or any other way in which Cord's goals do not exactly match the PnP's. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="1070" alt="Screenshot 2024-11-01 at 10 46 31" src="https://github.com/user-attachments/assets/37f6fd0a-a8ec-48d7-9bb5-4fc2824add24">

![Screenshot 2024-11-01 at 10 45 05](https://github.com/user-attachments/assets/d64271a2-8baa-41f4-a381-3c788e1772db)

**Why fix It:** While Cord Field may extract initial goals, it faces challenges when trying to match additional goals with the same book and verse count after a Change to Plan, for example. If it cannot match these "unspecified" scripture references, it may incorrectly drop a goal as a duplicate, leading to unuploaded goals and missing progress information. Consequently, translation progress for this language will not appear in CordField or downstream reports, like investor, velocity tracking reports, or other DOMO cards.

**How to Fix:** Bring the goals in Cord Field and the goals in the Planning tab of the PnP into exact alignment. This may require updating Cord and/or your PnP, depending on your specific situation.

**Step One**, check Cord Field's goals. If the error is clearly in 1 of Cord's goals, delete the erroneous goal in Cord and create a corrected one. Then, check the Planning tab of your PnP for errors. If your PnP has multiple goals in the same book with the same number of verses, add specific Scripture references<sup>*</sup> to the "My Notes" column for each goal in the set. Please ensure that only "Scripture" is added to the "My Notes" column, without any additional notes (e.g., Genesis 1:1-25)<sup>**</sup>. Save your document.

**Step Two:**
In Cord Field, manually delete all previously uploaded unspecified goals (e.g., Genesis 25/1533) from the language engagement card. Simply uploading a new version of the PnP and trying to re-extract goals will not remove the old ones; each existing goal must be deleted individually. After you have made these updates, re-upload the PnP to the Planning Spreadsheet card. Additionally, make sure to go back into each goal to add the distribution methods, identify the partners responsible for those distribution methods, and verify that the completion descriptions are accurate.

**Step Three:** In your quarterly report, click the small refresh icon on the PnP File card to attempt to re-extract progress data from this report now that the goals have been corrected. 

***

*For examples of approved Scripture references, please visit the [Scripture Reference Guide](https://github.com/SeedCompany/cord-docs/wiki/Scripture-Reference-Guide) page.

**It is acknowledged that "My Notes" is normally used to record both Scripture references and other management info. For the moment, in resolving this particular error, Cord Field is not able to process both a Scripture reference and other management notes in the "My Notes" 
column. To resolve this specific issue, please leave only a Scripture reference in "My Notes", being sure to maintain your management 
notes in another way (i.e. in a blank column out to the right, using the Comment feature in Excel, or by taking a note outside the PnP).

***

## 8. Mismatched Reporting Quarter

<img width="245" alt="Mismatched Reporting Quarter" src="https://github.com/user-attachments/assets/2a338586-0b1d-4880-ac80-6f260b93e142">


**Description:** The quarter reported in Cord Field (1st screenshot below) does not match the Reporting Quarter selected on the PnP (2nd screenshot below). 

**Where:** Progress tab (PnP) | Quarterly Reports card (Cord)

<img width="397" alt="Screenshot 2024-11-11 at 13 53 12" src="https://github.com/user-attachments/assets/72a040c3-195b-4b79-88c9-0dfa6798a0f7"> 
<img width="709" alt="Screenshot 2024-11-11 at 15 24 51" src="https://github.com/user-attachments/assets/62078e4a-e69f-48c6-9c05-c75208883926">
<br><br>
<img width="1005" alt="Screenshot 2024-11-11 at 13 47 05" src="https://github.com/user-attachments/assets/d0d82b9a-c7d3-4c9e-90db-d71dee220f21">
<img width="807" alt="Screenshot 2024-11-11 at 15 25 20" src="https://github.com/user-attachments/assets/97c1dddf-7713-4a55-b95c-06ba984d73ea">
<br><br>

**Why fix It:** If the Reporting Quarter selected on your PNP does not match the quarter reported in Cord, the summary percentages will not upload to Cord (3rd screenshot above) as they will not show on your PnP for Quarterly, Yearly, and Cumulative progress (4th screenshot above).

**How to Fix:** In the Progress tab of your PnP, make sure to select the correct Reporting Quarter and Year. In Cord Field, ensure that you are uploading your Progress Report to the appropriate quarter. The Reporting Quarter and Year in your PnP must be the same as or later than the quarter you are reporting on. For example, if you are uploading a Progress Report for Q2 of 2024 in Cord, you should select the Reporting Quarter for Q2 of 2024 or a later quarter in your PnP.


## 9. Step is not planned

<img width="196" alt="Step is not planned" src="https://github.com/user-attachments/assets/932a9d8d-78da-45d5-b73e-76ec54d50387" />

**Description:** The quarterly report contains goals or steps of goals that lack corresponding plans recorded in Cord Field for this project. 

**Where:** Planning or Progress tab (PnP) | Planning Spreadsheet or Quarterly Reports card (Cord)

**Why Fix It:** If a step was mistakenly omitted from the Planning tab or progress was incorrectly recorded on the Progress tab, the cumulative progress may display inaccurate data, and all downstream reports will reflect that inaccuracy.

**How to Fix:** 

**Scenario 1:** If this is simply "bonus work" beyond the approved goals and you do not intend to officially modify the goals through a Change to Plan at this time, you can disregard this warning. The error message will continue to appear, but it is not a concern in this situation. Remember, the goal is not to eliminate all system errors but to maintain accurate data!

**Scenario 2:** If a step was mistakenly omitted from the Planning tab and should have been included (for example, after a Change to Plan), please update the Planning tab of your PnP and adjust the goals in Cord Field accordingly. Additionally, you may want to re-extract the goals to the Planning Spreadsheet card. If Cord did not properly extract the steps for all goals, please correct this manually. Afterwards, re-upload your report to the Quarterly Reports card. 

**Scenario 3:** If progress was recorded in error (due to a data entry mistake), be sure to delete the incorrect progress entry from your PnP and then re-upload the report to the Quarterly Reports card.


## 10. Project dates are different from what is declared in CORD

<img width="798" alt="MOU dates Mismatch" src="https://github.com/user-attachments/assets/4d70b9ac-e643-4e7e-b6d9-2f1ae13e18f1" />

**Description:** The project dates in the PnP do not match those listed for the Project or Engagement in CORD. 

**Where:** Planning tab (PnP) | Planning Spreadsheet Card and Quarterly Reports card (Cord)

**Why Fix It:** If the PnP dates do not align with the dates in Cord Field, Cord will prevent the extraction of goals when the PnP is uploaded to the Planning Spreadsheet card. This may also affect the extraction of progress during the Quarterly Reports upload, which could impact all downstream reports that rely on that data.

**How to Fix:** 

**Scenario 1:** If the dates in the PnP are incorrect, please update them in the Planning tab by double-clicking on the cells and adjusting the dates. If the error is in Cord Field, the FPM can change the MOU dates by clicking on the "Start - End" dates field for projects that are “In Development.” For projects that are “Active,” the Financial Analyst is the designated team member who can modify dates in Cord, so please contact them for assistance.

<img width="266" alt="PnP MOU dates update" src="https://github.com/user-attachments/assets/768ed10e-7591-41ab-afde-8b895e1b0a25" />

<img width="745" alt="Project Dates Update" src="https://github.com/user-attachments/assets/4212516d-a283-43ef-98d6-5342db55142c" />

**Scenario 2:** If this is a cluster project and one or more engagements have MOU date ranges that differ from the project’s, please ensure that you specify the engagement dates on the engagement page. If the engagement date fields are left blank, Cord will automatically use the project’s MOU dates.

<img width="1235" alt="Engagement Dates Update" src="https://github.com/user-attachments/assets/ec2696d4-42e4-486e-9c37-d26be0793576" />

**Scenario 3:** If the project has undergone a Change to Plan (CtP) and the PnPs that precede the CtP are triggering the error message*, you may safely disregard this message if you would like to retain the PnP’s original dates. **In this scenario, downstream data will not be affected.**

*Under normal circumstances, FPMs should not encounter this error after a CtP. However, if the development team performs a system-wide re-extraction of PnPs as part of a major system update, or if a Team Member actively re-extracts the PnPs, the error will appear in CF. In these cases, the only solutions are to either update the MOU dates or disregard the error message, as previously mentioned.


























































***
