<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-37-59" src="https://github.com/user-attachments/assets/96765a57-72c6-4094-8675-81f69cb8914e" /># -NETWORKWALLS-TESTIMONY-BO84-WK4-mediroza-V1
MY FOURTH WEEK OF CYBERSECURITY INTERNSHIP
# -NETWORKWALLS-TESTIMONY-BO84-WK4-mediroza-V1
MY FOURTH WEEK OF CYBERSECURITY INTERNSHIP
# FIRSTLY,OUR TARGET HERE IS https://medirozahospital.com
# SCOPE:Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report.
# RULES:Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope.
# AUTHORIZATION:The client has provided written authorisation to conduct security testing on their web infrastructure.
THERE ARE FOUR TASKS WE WANT TO DO HERE,
# TASK 1:Initial Access
# Attack the website and retrieve 3 Confidential patient PDF lab reports.
# TASK2:Data Extraction
# Crack the encryption on all 3 retrieved files.
# TASK3:Attack (cracking)
# Find staff salaries and shareholderdetails of the hospital.
# TASK 4:Pentest Report
# Write a professional penetration testing report for the client.
TASK1
first we tried using curl to retirev everything in the page we want to find for

<img width="1366" height="768" alt="Screenshot From 2026-12-03 12-57-03" src="https://github.com/user-attachments/assets/cd7b1d8f-9f27-4237-aaf8-db224c7c6296" />

then we had to make the file readable to human

<img width="1366" height="768" alt="Screenshot From 2026-12-03 12-58-33" src="https://github.com/user-attachments/assets/bcd3ba03-4628-4868-adb2-7a3250ed3b94" />

then we had to check the output of the file we saved cat out.txt |uro | grep -e '|.pdf|',uro filters out the boring text and grep searches for the pdf file

<img width="1366" height="768" alt="Screenshot From 2026-12-03 13-04-24" src="https://github.com/user-attachments/assets/a10cad2d-eaf9-4780-b1d2-1b9ea3480e56" />

# TASK2

then we had to use webarchive org to check the link to those pdf files

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-21-33" src="https://github.com/user-attachments/assets/d5d86560-9223-44da-9576-f88ed225213d" />

THEN CHECK THE LOGINPAGE

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-30-50" src="https://github.com/user-attachments/assets/1c1c9328-efd4-4dd2-b8d4-ff1f91cde795" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-33-43" src="https://github.com/user-attachments/assets/2b4831c1-ddad-4bed-a033-476826297d85" />

WE USED NETWORKWALKS HASH CALCULATOR TO DENCRPYT EVERYTHING
Patient1 data
<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-46-04" src="https://github.com/user-attachments/assets/34a7b56e-d6b2-454b-82bc-315a8a4f1d66" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-48-49" src="https://github.com/user-attachments/assets/e6ba7817-343c-4169-9a2a-5d0a551450bf" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-49-40" src="https://github.com/user-attachments/assets/5a648076-ba4e-4d63-811c-9a5136f07423" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-50-29" src="https://github.com/user-attachments/assets/f3957ced-a2e7-4e33-b320-7fca65356180" />

patient2 data

<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-37-59" src="https://github.com/user-attachments/assets/02faa2eb-79b4-4d06-b38d-4f0adad9f276" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-51-35" src="https://github.com/user-attachments/assets/f2c4f12a-6d23-47a4-bc30-e8227256c84b" />


<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-52-16" src="https://github.com/user-attachments/assets/d3bde3d2-b263-43b0-ab50-6a26eb2b018a" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-52-57" src="https://github.com/user-attachments/assets/a043597d-7de8-4af9-9c17-6d39c7999dac" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-53-15" src="https://github.com/user-attachments/assets/caccce8c-269f-4aa0-92c5-9018869f3fc6" />

patient 3 data

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-56-33" src="https://github.com/user-attachments/assets/bf7c3748-f70e-4ac3-a9b9-ccbfefcd4081" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-57-50" src="https://github.com/user-attachments/assets/721cf86d-9c43-40f4-b6a0-0eb2f1eb80ce" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-59-38" src="https://github.com/user-attachments/assets/16c4c27a-e34d-48f9-add0-acddd516483a" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-59-59" src="https://github.com/user-attachments/assets/facb1d5d-6827-4d46-930e-4cb155bfd2f6" />


# TASK3-DEEP RECONAISSANCE
FIRST WE HAD TO DENCRPYPT THE FILE
<img width="1366" height="768" alt="Screenshot From 2026-12-03 14-59-59" src="https://github.com/user-attachments/assets/68ccc90d-b8f0-47d4-b434-433ba6503f4b" />
SECOND,CHECK THE METADATA OF THE FILE

<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-14-40" src="https://github.com/user-attachments/assets/984264b7-0701-4e82-ba2f-f79da822bec2" />

THIRD,U WOULD SEE SOMETHING BAKCUP HAS BEEN MOVED TO OLD, SEARCH THE WEBISTE AND PUT THE ENDPOINT AT OLD

<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-17-03" src="https://github.com/user-attachments/assets/7aa778fa-dd12-4747-95c2-80a7b3c0f0fb" />

CHECK THE DB.SQL FILE

<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-18-02" src="https://github.com/user-attachments/assets/f196f6bc-172a-42da-a6f8-6edf283bc20a" />

FORM THAT INSERT STAFF ROW,PASTE EVERYTHNG THAT IS THERE TO AI TO MAKE IT UNDERSTANABLE TO U


<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-24-33" src="https://github.com/user-attachments/assets/65dbfd79-8551-4404-ba8f-de19b75b1b18" />

THEN ALSO PASTE FROM THAT INSERT INTO SHAREHOLDERS INTO AI TO MAKE IT UNDERSTANDABLE TO U

<img width="1366" height="768" alt="Screenshot From 2026-12-03 15-47-16" src="https://github.com/user-attachments/assets/f5121a03-ba38-4325-a43c-930acc2116c2" />

 # TASK4,WRITE A PENETRATION TESTING REPORT

 <img width="1366" height="768" alt="Screenshot From 2026-12-03 15-29-18" src="https://github.com/user-attachments/assets/cdb29313-5b45-4186-bf0e-335a6b6058a9" />








