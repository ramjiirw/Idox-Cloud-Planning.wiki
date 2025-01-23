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

[Back to top](https://github.com/ramjiirw/Idox-Cloud-Planning/wiki/Idox-Cloud-DC-Comms-Training#idox-cloud-training-environment-form)

## Course PowerPoint


[Idox Cloud DC Communications Training.pdf](https://github.com/user-attachments/files/18444134/Idox.Cloud.DC.Communications.Training.pdf)  <br><br>


## Course Evaluation

<b> https://www.smartsurvey.co.uk/s/IdoxTraining/ </b> 

![image](https://github.com/user-attachments/assets/9e1d0c10-909d-4ede-a24f-958d849da1b0)

Course to select: **Idox Cloud Communications Training**   <br><br>

## Idox Cloud Training URL

https://gb-planning-idoxtest.tascomi.com/authgate/  <br><br>

## Idox Cloud Training User Logins  <br>

![image](https://github.com/user-attachments/assets/1705d9da-558a-4b6e-a0ef-f3a7c2bb6caa)  <br><br>
![image](https://github.com/user-attachments/assets/70dd0169-bd6b-451d-ae53-c787cbf98ae3)  <br><br>

[Back to top](https://github.com/ramjiirw/Idox-Cloud-Planning/wiki/Idox-Cloud-DC-Comms-Training#idox-cloud-training-environment-form)

# Smarty Codes  <br>

<br>Today's Date:  <br>
{$smarty.now|date_format:"%D"}  <br><br>

 Application Reference: {$Application->application_reference_number}  <br><br>

Applicant: {$Application->Applicant->firstname} {$Application->Applicant->surname}  <br><br>

**Address**  <br>

Site Address One Line: {$Application->SiteAddress->formatted_display_address}  <br>
Site Address Long Address BLOCK: {$Application->SiteAddress->formatted_long_address}  <br>
Site Address Short Address: {$Application->SiteAddress->formatted_display_short_address}  <br><br>

Proposal: {$Application->proposal}  <br>

Valid Date: {$Application->valid_date|date_format:"%d-%m-%Y"}  <br>

Application Type Code: {$Application->ApplicationType->code}  <br>
Application Type Description: {$Application->ApplicationType->name}  <br>

Officer Name: {$Application->Officer->forename} {$Application->Officer->surname}  <br>
Officer Job Title: {$Application->Officer->job_title}  <br>

Officer Email: {$Application->Officer->email}  <br>

Total Fee Paid: {$Application->total_fee_paid}  <br><br>

## Smarty Codes: Date Formatting  <br>
e.g. 1 January 2025 <br>
This is the Coding for Formatting a date that can be added to the Smarty Code: <b>|date_format:"%e %B %Y"}</b> <br>

Formatted Today's Date:  <br>
{$smarty.now|date_format:"%e %B %Y"}  <br><br>

Short Date: Valid Date: {$Application->valid_date|date_format:"%d/%m/%Y"}  <br>
Long Date: Valid Date: {$Application->valid_date|date_format:"%e %B %Y"}  <br>


## Smarty Codes: Calculating Dates  <br>

Today's Date + 14 Days: {"+14 days"|strtotime|date_format:"%e %B %Y"}  <br>


Valid Date: {$Application->valid_date|date_format:"%d-%m-%Y"}   <br>
{assign var="date" value= $Application->valid_date|@strtotime + (60\*60\*24*14)}   <br>
{assign var="date2" value=$date|date_format:"%e %B %Y"}   <br>
Valid Date +14 Days: {$date2}   <br>




## Strip RTF  <br>

Proposal: {$Application->proposal}  <br>
Proposal Strip Carriage Return: {$Application->proposal|htmlspecialchars_decode|strip_tags}    <br><br>

## Conditional Smarty Codes  <br>

**IF Equals**  <br>

Application Type: {if $Application->ApplicationType->code == "FULL"}This is a Full Application{/if}   <br><br>

**IF  Contains**  <br>

{if $Application->DecisionType->name|strstr:Grant}The application has been Granted subject to conditions{/if}   <br><br>

**IF Null/Empty (No Ward)**  <br>

{if empty ($Application->Applicant->ward_code)}The application has no Ward selected{/if}   <br><br>

**IF Else (If No Agent then Applicant)**  <br>

{If !empty($Application->Agent->surname)} Agent Name: {$Application->Agent->firstname} {$Application->Agent->surname}{else} Applicant Name: {$Application->Applicant->firstname} {$Application->Applicant->surname}{/if}   <br><br>

**IF Else Agents/Applicant's Address (If No Agent then Applicant Name & Address)**  <br>

{If !empty($Application->Agent->surname)} Agent Name & Address: {$Application->Agent->firstname} {$Application->Agent->surname}, {$Application->Agent->Location->formatted_display_address}.{else} Applicant Name & Address: {$Application->Applicant->firstname} {$Application->Applicant->surname}, {$Application->Applicant->Location->formatted_display_address}.{/if}   <br><br>

[Back to top](https://github.com/ramjiirw/Idox-Cloud-Planning/wiki/Idox-Cloud-DC-Comms-Training#idox-cloud-training-environment-form)

## Smarty Loops/Repeats   <br>

**Loops Foreach [Repeat Statements - Decision Conditions]**   <br>

{foreach from=$Assessment->AssessmentConditionsPhraseMap->data item=row}   <br>
Condition {$row->load_order}. {$row->StandardPhrase->description}   <br>
{/foreach}    <br> <br>

**Loops Foreach [Repeat Statements - Site Visits] Else**   <br>

Site Visit: {foreach from=$Assessment->SiteVisit->data item=row}   <br>
{$row->visit_date|date_format:"%d-%m-%Y"} {$row->notes}   <br>
{foreachelse}   <br>
No site visits have been entered   <br>
{/foreach}   <br><br>

**Loops Foreach [Repeat Statements] First or Last**   <br>

First Condition: {foreach from=$Assessment->AssessmentConditionsPhraseMap->data item=row}{if $row@first}{$row->StandardPhrase->description}{/if}{/foreach}   <br><br>

Last Condition: {foreach from=$Assessment->AssessmentConditionsPhraseMap->data item=row}{if $row@last}{$row->StandardPhrase->description}{/if}{/foreach}   <br><br>

[Back to top](https://github.com/ramjiirw/Idox-Cloud-Planning/wiki/Idox-Cloud-DC-Comms-Training#idox-cloud-training-environment-form)