## Idox Cloud Training Environment Form 

<br>  **Idox highly recommend the use of <u>two screens</u> during the training**  <br><br>

Please ensure to action what is required in the form, including <u>the section(s) in yellow</u>  <br><br>

![image](https://github.com/user-attachments/assets/ebcf2ee9-204b-4d78-a7f1-4885765d805f)
![image](https://github.com/user-attachments/assets/3e39bcd2-d028-43a7-95e8-12c5d16aad4b)
![image](https://github.com/user-attachments/assets/b3f4131f-e690-47ae-829a-c147da40eb3a)
![image](https://github.com/user-attachments/assets/a937b436-b3c9-49ef-a131-fb0ec549233d)

## Course Profile

![image](https://github.com/user-attachments/assets/ef624ed6-8257-4e8b-8d28-20b994c7cb28)
![image](https://github.com/user-attachments/assets/4be31a10-4312-42aa-89f0-b796559067f5)

## Course PowerPoint




## Idox Cloud Training URL

https://gb-planning-idoxtest.tascomi.com/authgate/  <br><br>

## Idox Cloud Training User Logins  <br>

![image](https://github.com/user-attachments/assets/ebb1c5f2-b301-4307-879c-744fa46f8eb9)  <br><br>
![image](https://github.com/user-attachments/assets/97b5ce80-eaca-4b91-9be6-db73f61be704)  <br><br>

## COMMS Course Word Template

Please download this document in time for your training. Ensure you can access it during the training

[BC Comms Course Template.docx](https://github.com/user-attachments/files/17343993/BC.Comms.Course.Template.docx)
<br><br>

## COMMS Codes Download

[Idox Cloud BC Communication Codes.xlsx](https://github.com/user-attachments/files/17346094/Idox.Cloud.BC.Communication.Codes.xlsx)
<br><br>

# Smarty Codes  <br>

Applicant Name & Address: <br>
{$ApplicationArr.Applicant->contact_name}  <br>
{$ApplicationArr.Applicant->formatted_long_address}  <br><br>

Application Reference:  <br>
{$ApplicationArr.application_number}  <br><br>

Officer Name:  <br>
{$ApplicationArr.surveyors_firstname} {$ApplicationArr.surveyors_surname}  <br><br>
Officer Phone:  <br>
{$ApplicationArr.surveyors_telephone_number}  <br><br>
Officer Mobile:  <br>
{$ApplicationArr.surveyors_mobile_number}  <br><br>
Officer Email:  <br>
{$ApplicationArr.surveyor_email}  <br><br>

Today's Date:  <br>
{$smarty.now|date_format:"%D"}  <br><br>

Applicant Name:  <br>
{$ApplicationArr.Applicant->contact_name}  <br><br>

Site Address:  <br>
{$ApplicationArr.Location->formatted_display_address}  <br><br>
Description of Works:  <br>{$ApplicationArr.description}  <br><br>

Valid Date:  <br>
{$ApplicationArr.valid_date}  <br><br>

Plan Checker/Assessor:  <br>
{$ApplicationArr.assessors_firstname} {$ApplicationArr.assessors_surname}  <br><br>

Commencement Date:  <br>
{$ApplicationArr.formatted_commencement_date}  <br><br>

Fee Paid:  <br>
{$FeeTotalsArr.overall_fee_total_inc_vat}  <br><br>

## Smarty Codes: Date Formatting  <br>
e.g. 1 January 2025 <br>
This is the Coding for Formatting a date that can be added to the Smarty Code: <b>|date_format:"%e %B %Y"}</b> <br>

Formatted Today's Date:  <br>
{$smarty.now|date_format:"%e %B %Y"}  <br><br>
Formatted  Valid Date:  <br>
{$ApplicationArr.valid_date|date_format:"%e %B %Y"}  <br><br>
Formatted Commencement Date:  <br>
{$ApplicationArr.formatted_commencement_date|date_format:"%e %B %Y"}  <br><br>

**Other Date Formatting Examples**  <br><br>
![image](https://github.com/user-attachments/assets/2b26a6b5-4698-4703-93e7-c364c79c5756)


## Conditional Smarty Codes  <br>

**IF Empty Agent or Applicant**  <br>

{if !empty($ApplicationArr.Agent->surname)}{$ApplicationArr.Agent->contact_name}{else}{$ApplicationArr.Applicant->contact_name}{/if}  <br><br>

**IF Empty Agent or Applicant and Address**  <br>

{if !empty($ApplicationArr.Agent->surname)}{$ApplicationArr.Agent->contact_name}  <br>
{$ApplicationArr.Agent->formatted_long_address}{else}{$ApplicationArr.Applicant->contact_name}  <br>
{$ApplicationArr.Applicant->formatted_long_address}  <br>
{/if}  <br><br>

**IF Conditional Operators**  <br>

{if $ApplicationArr.DecisionStatus->name =="Completed"}Your Application is at the Completed Decision Status{else}Your application is still open and not yet had its completion{/if}  <br><br>

**IF Conditional Operators Nesting**  <br>

Application Status: {if $ApplicationArr.DecisionStatus->name =="Approval"}Your application is now approved{elseif $ApplicationArr.DecisionStatus->name =="Cancelled"}Your application has been cancelled{elseif $ApplicationArr.DecisionStatus->name =="Valid"}Your application has been made valid{else}Your case has not yet received its Approval{/if}  <br><br>



## Smarty Loops/Repeats   <br>

**Plan Assessment Paragraph Text**  <br>
(Test by creating communication from Plan Assessments tab) <br><br>

{foreach from=$StandardPhrases item=StandardPhrase} {if !empty($StandardPhrase->StandardPhrase->code)}{$StandardPhrase->StandardPhrase->code}&emsp;&emsp;{$StandardPhrase->standard_phrase_description}   <br>
{/if}  <br>
{foreachelse}   <br>
No phrases have been added to this assessment/inspection{/foreach}   <br>

