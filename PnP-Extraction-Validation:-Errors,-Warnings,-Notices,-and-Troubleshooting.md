This page serves as a guide to the new PnP extraction validation feature in Cord Field. The guide is organized by type and may include examples of different scenarios, along with applicable troubleshooting steps.


<img width="578" alt="PnP Validation 1" src="https://github.com/user-attachments/assets/623041ee-2ef8-447e-90d7-1cf679542b97">

<img width="1252" alt="PnP Validation Summary" src="https://github.com/user-attachments/assets/0a459473-01f1-4acf-b2de-d263d93713fc">


# 1. Errors: ![Errors](https://github.com/user-attachments/assets/14bbbccc-0e67-46b3-96a8-e2b426483e86)


## 1.1 Mismatch between the planned scripture in "My Notes" column and the number of verses to translate
Remedy: Please ensure that the number of "Lifetime Verses to Translate" matches the number of verses in the scripture range listed in the "My Notes" column. Once corrected, please update and save the planning sheet and then re-upload the planning sheet to the planning card.

## 1.2 Mismatch between the planned scripture in "Books" column and the number of verses to translate
Remedy: Please ensure that the number of "Lifetime Verses to Translate" matches the number of verses in the scripture range listed in the "Verses in Book" column. Once corrected, update and save the planning sheet before re-uploading it to the planning card.

## 1.3 <img width="317" alt="Screenshot 2024-10-31 at 09 10 26" src="https://github.com/user-attachments/assets/05e9e627-6120-4392-ab30-a23e92978d65">

Description: We recognize that partners often have unique workflows, and updating step labels can help align with the translation work being carried out. However, Cord Field currently offers limited flexibility concerning the step labels in the PnP spreadsheet. While minor adjustments that closely resemble the original headers are permissible and should not create issues, significant changes to these labels have resulted in data extraction problems. These problems hinder our ability to extract goals and evaluate progress effectively.

See the standard step headers for written translation projects in the provided screenshot below. For a list of approved step header labels for different methodologies, refer to [Approaches & Methodologies](https://github.com/SeedCompany/cord-docs/wiki/Approaches-&-Methodologies#methodology-steps).

<img width="439" alt="Good Labels" src="https://github.com/user-attachments/assets/794fddd6-4d28-4636-9c07-440beb2306a9">

Below is an example of step headers that caused data extraction issues.

<img width="470" alt="Bad Labels" src="https://github.com/user-attachments/assets/795c2332-cae3-4d14-8327-5dece4ad3497">

  
Remedy: Please review and update the step headers according to the approved labels in the planning tab. After making the corrections, save and re-upload the PnP to the Planning and Quarterly Reports cards.

## 1.4 The verses to translate exceeds total verses in book
Remedy: Please ensure that the number of "Lifetime Verses to Translate" does not exceed the number of verses in the "Verses in Book" column. Make the necessary corrections, save the planning sheet, and re-upload it to the planning card.

## 1.5 Could not determine book reference
Remedy: Please ensure that the book name entered is valid. After updating, please save and re-upload the planning sheet to the planning card.

## 1.6 Step(s) of goal(s) are planned to be complete **after** this project's fiscal years
Remedy: Please update the planning sheet to ensure that the goals are scheduled for completion within the project's fiscal years. Once updated, save and re-upload the planning sheet to the planning card.

## 1.7 Step(s) of goal(s) are marked complete **after** this project's date range
Remedy: Please review the progress sheet to ensure that the goals are set to be completed within the project's date range. Once reviewed, save and re-upload the progress sheet in the Quarterly Report card.

## 1.8 Unable to distinguish goal row to goal in CORD
Remedy: This issue may occur when there are multiple goals on the planning sheet that refer to the same book and have the same number of lifetime verses to translate, but no scripture references are provided. To fix this, you will need to remove the existing unspecified goals (e.g. Genesis 25/1533) from the Cordfield user interface. Then, update the planning sheet by adding the specific scripture references in the "My Notes" column for each goal in the set. After updating and saving the specific scripture references, re-upload the planning sheet to the planning card in Cordfield.

## 1.9 No goals found
Remedy: Please add the goals to the PnP planning sheet and then upload it to the planning card.

## 1.10 Missing progress summary percents
Remedy: Please ensure that progress for the reporting quarter has been updated. Once updated, please re-upload the progress sheet to the Quarterly Report card.


# 2. Warnings: ![Medium Warnings](https://github.com/user-attachments/assets/7dda2f9a-c7f6-4784-b68b-cb59a9ea6c54)


## 2.1 Unspecified scripture reference
Remedy: For improved accuracy and reduced errors, it is recommended to only include the scripture reference in the "My Notes" column without adding any extra notes. The approved formats for scripture reference can be found in the [Scripture Reference Guide](https://github.com/SeedCompany/cord-docs/wiki/Scripture-Reference-Guide). Once you update and save the planning sheet with the specific scripture reference, re-upload the planning sheet to the planning card.

## 2.2 No book name given
* Remedy: Please ensure that the book name is entered for all the desired goals. Once updated, save and re-upload the planning sheet to the planning card.


# 3. Notices: ![Notice](https://github.com/user-attachments/assets/4419190c-2d7e-4c71-8b71-1dedd1c7ccf6)



## 3.1 Step(s) of goal(s) were finished **before** this project's fiscal years
* Ignoring goal(s) completed before the project's fiscal years, this notice is informational only and requires no action.

## 3.2 Step(s) of goal(s) were finished **before** this project started
* Ignoring goal(s) completed before the project started, this notice is informational only and requires no action.





























































