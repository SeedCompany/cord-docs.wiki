This page serves as a guide to the new PnP extraction validation feature in Cord Field. Once a quarterly progress report has been uploaded to the Quarterly Reports card, Cord Field will log any Errors and Notices that were captured during the extraction process. A red Error icon will appear, displaying a badge that indicates the number of errors found during the upload. Notices will be marked with a blue comment icon.


<img width="578" alt="PnP Validation 1" src="https://github.com/user-attachments/assets/623041ee-2ef8-447e-90d7-1cf679542b97">


# <img width="33" alt="Error" src="https://github.com/user-attachments/assets/d519920d-1ec5-4702-af1e-f17b7a815421"> Errors


## Mismatch between the planned scripture in "My Notes" column and the number of verses to translate

<img width="766" alt="Mismatch MyNotes" src="https://github.com/user-attachments/assets/55a81fdc-9744-47f1-8804-2b30fd2382a4">

**Description:** The total verse count in the scripture range listed in the "My Notes" column does not match the total verse count in the "Lifetime Verses to Translate" column. As a result, Cord Field cannot process and upload goals when there is a discrepancy in the verse counts.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Matthew 1 verse count (1)](https://github.com/user-attachments/assets/a2960cb4-6261-4eeb-970e-f3b5c8f443ab)


**How to Fix:** Please verify that the number of "Lifetime Verses to Translate" corresponds with the total number of verses in the scripture range noted in the "My Notes" column. After making any necessary corrections, update and save your document, then re-upload it to the Planning Spreadsheet card in Cord.


## Mismatch between the planned scripture in Books or Scripture Reference column and the number of verses to translate

**Description:** The total number of verses in the scripture range listed in the "Books" or "Scripture Reference" column does not match the total verse count shown in the "Number of Verses to Translate" column. Cord Field is unable to process and upload goals when there are discrepancies in the verse counts.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Screenshot 2024-10-31 at 4 12 16 PM](https://github.com/user-attachments/assets/391b06ef-becc-4415-ad99-be2fc771ef7c)

**How to Fix**: Please make sure that the total number of "Lifetime Verses to Translate" corresponds with the number of verses specified in the “Verses in Book” column. After making the necessary corrections, update and save your document, and then re-upload it to the Planning Spreadsheet card in Cord.

## Step Header Label is Non Standard  
<img width="317" alt="Step headers are non standard" src="https://github.com/user-attachments/assets/b5b1dedf-1495-4285-8c1b-d74059b57683">


**Description:** Changes to the step headers may lead to failures in data extraction for goals and their progress. If these changes are not addressed, Cord Field may not extract your goals when you upload them to the Planning Spreadsheet card, and it may also fail to record the progress of those goals when you upload your PnP to the Quarterly Reports card.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="787" alt="Step Header example" src="https://github.com/user-attachments/assets/cb37c852-3392-4ac1-b21e-b99ef6fd914c">
<br><br> 

**How to Fix:** Please review and correct the step headers in the planning tab to align with the approved labels for the desired approach below. After making the necessary corrections, save the document and re-upload it to the Planning Spreadsheet and Quarterly Reports cards. 

**Methodology Steps for Written and Visual Approaches:** 

<img width="439" alt="Written Visual" src="https://github.com/user-attachments/assets/863ba161-d900-4503-8de6-191ab3c08982">


**Methodology Steps for Oral Translation Approach:** 

<img width="483" alt="Oral Translation Steps" src="https://github.com/user-attachments/assets/beac414d-820c-4e0d-a02f-e6d5a1bc8698">


**Methodology Steps for Oral Stories Approach:**

<img width="351" alt="Oral Stories Steps" src="https://github.com/user-attachments/assets/07926478-57bc-4413-bdc1-03ab13aee868">
<br><br> 

For more information on Approaches and Methodologies, visit the [Approaches & Methodologies](https://github.com/SeedCompany/cord-docs/wiki/Approaches-&-Methodologies) page.

## The verses to translate exceeds total verses in book

![Verses to Translate Exceed](https://github.com/user-attachments/assets/464238a5-6ef2-41c5-ba25-a176a64a8dab)

**Description:** The total verse count in the "verses to translate" column exceeds the total verse count found in the "Books" column. AS a result, Cord Field will not process and upload the goals with mismatching verse counts.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

![Screenshot 2024-10-31 at 5 30 55 PM](https://github.com/user-attachments/assets/3988e07f-aa03-407d-99b2-b0ee601746b9)


**How to Fix**: Please ensure that the number of "Lifetime Verses to Translate" matches the number of verses listed in the "Verses in Book" column. After making the necessary corrections, update and save your document, then re-upload it to the Planning Spreadsheet card.


## Step(s) of goal(s) are planned to be complete **after** this project's fiscal years

![After Fiscal Year](https://github.com/user-attachments/assets/be834183-8f33-4c9d-88cf-712905a2d35f)

**Description:** If one or more of your goals are scheduled to be completed after the project's fiscal year, Cord will flag this with an error message. If a goal is incorrectly planned for completion after the fiscal year, Cord will not extract the "Completed" step. This will, in turn, affect the extraction of progress data.

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="753" alt="Plan to complete after FY" src="https://github.com/user-attachments/assets/e3ce498c-da3b-4080-94ea-76ee8038901d">

![Screenshot 2024-11-01 at 09 20 20](https://github.com/user-attachments/assets/01a8b3cd-d51b-4c62-a521-3beabff507c3)
*Notice that the "Justin Stanford Check" step was not extracted because it is not a standard step header.

**How to Fix:** In the Planning tab of your PnP, please review the goals and ensure they are scheduled for completion within the project's fiscal years. After making any necessary updates, be sure to save the changes. In Cord Field, manually delete any affected goals. Once you have completed these steps, re-upload the revised PnP to the Planning Spreadsheet card.

## Step(s) of goal(s) are marked complete **after** this project's date range
![After date range](https://github.com/user-attachments/assets/89546cc4-c4ab-4c1a-ae60-7c8a1b928bd9)

**Description:** If any of your goals are incorrectly marked in the Progress tab to be completed after the specified date range of the project, Cord will display an error message. As a result, Cord will not extract progress for the goals that are labeled as "Completed" beyond the designated date range.

**Where:** Progress tab (PnP) | Quarterly Reports card (Cord)

<img width="594" alt="Date Range 1" src="https://github.com/user-attachments/assets/46ce45ee-433b-45ba-abe6-5f04500b8296">
<img width="753" alt="Date Range 2" src="https://github.com/user-attachments/assets/b6eaf436-5fbd-4c05-a0b1-13cf94df543e">


**How to Fix:** In the Progress tab of your PnP, please review the goals and ensure they are marked to be completed within the project's date range. After making any necessary updates, save your document and re-upload it to the Quarterly Reports card in Cord.

## Unable to distinguish goal row to goal in CORD
![Unable to distinguish Goal row](https://github.com/user-attachments/assets/00d1f63b-b721-461a-9c02-13704fe0d036)


**Description:** This issue can occur in the rare situation where you have multiple goals on the planning tab that refer to the same book and have the same number of lifetime verses to translate, yet no scripture references are provided to distinguish them. While CordField may be able to extract the goals initially, the real challenge arises when the system attempts to match additional goals that have the same book and verse count if a change to plan occurs. Because the system is not able to match these additional "unspecified" scripture references, the system may drop a goal inadvertently thinking its a duplicate. Without correction the goal may not be uploaded and progress information will not be captured. 

**Where:** Planning tab (PnP) | Planning Spreadsheet card (Cord)

<img width="1070" alt="Screenshot 2024-11-01 at 10 46 31" src="https://github.com/user-attachments/assets/37f6fd0a-a8ec-48d7-9bb5-4fc2824add24">

![Screenshot 2024-11-01 at 10 45 05](https://github.com/user-attachments/assets/d64271a2-8baa-41f4-a381-3c788e1772db)


**How to Fix:** In Cord Field, manually delete any existing unspecified goals (e.g., Genesis 25/1533) from the user interface. After that, update the Planning tab of your PnP by adding specific scripture references to the "My Notes" column for each goal in the set. Please ensure that only "Scripture" is added to the "My Notes" column, without any additional notes (e.g., Genesis 1:1-25). Once you have made these updates and saved the document, re-upload it to the Planning Spreadsheet card in Cord.

## Missing Summary Percents

![Missing Summary Percents](https://github.com/user-attachments/assets/2eab5777-0b35-4ddf-a228-486890e0df67)

**Description:** If your PnP is missing progress summary percentages, Cord Field will flag it. Missing summary percentages lead to inaccurate progress data reporting for Seed Company projects.

**Where:** Progress tab (PnP) | Quarterly Reports card (Cord)

![Planning Tab Missing Percents](https://github.com/user-attachments/assets/a68ff486-dc2d-48ae-a32d-df7fc45c78c3)

**How to Fix:** In the Progress tab, please review and ensure that your PnP shows percentages for the quarter in the “Cumulative” section and that the correct progress information is recorded in the Progress Table section for each goal. If you notice summary percentages and progress data in your file, it may indicate that your PnP file is corrupted. In this case, download the latest file from the [Field Operations Library](https://seedcompany.sharepoint.com/sites/FieldLibrary/SitePages/Field-Operations-Library.aspx). Transfer all the information from the corrupted document to the new file, and then re-upload the updated PnP to the appropriate cards.
# ![Notice](https://github.com/user-attachments/assets/7176b5d4-3558-4865-8230-cf2f4db851c8) Notices

## Unspecified scripture reference
Remedy: For improved accuracy and reduced errors, it is recommended to only include the scripture reference in the "My Notes" column without adding any extra notes. The approved formats for scripture reference can be found in the [Scripture Reference Guide](https://github.com/SeedCompany/cord-docs/wiki/Scripture-Reference-Guide). Once you update and save the planning sheet with the specific scripture reference, re-upload the planning sheet to the planning card.

## Step(s) of goal(s) were finished **before** this project's fiscal years
* Ignoring goal(s) completed before the project's fiscal years, this notice is informational only and requires no action.

## Step(s) of goal(s) were finished **before** this project started
* Ignoring goal(s) completed before the project started, this notice is informational only and requires no action.






























































***
