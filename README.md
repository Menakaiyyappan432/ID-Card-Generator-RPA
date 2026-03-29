

🤖 Enterprise ID Card Generator Bot (RPA)

This UiPath Bot automates the entire process of generating and distributing employee ID cards, ensuring 100% data accuracy and zero manual effort.

🌟 Advanced Automation Features:
- Data Integrity Check: Validates Excel records. If Name, Phone, or Email is missing, the bot logs an error and skips the row.
- Dynamic Image Handling: Automatically reads photo paths from Excel and inserts employee images into a Word Template.
- Status Reporting: - Success: Marks "Issue Completed" in the Excel status column.
                    - Failure:Logs the specific error message back to Excel for easy tracking.
- Auto-Conversion & Storage: Converts finalized Word documents to **PDF** and saves them in a local secured folder.
- Automated Email Dispatch: Sends the finalized PDF ID card directly to the employee's registered email address.

🛠️ Tech Stack & Tools:
- RPA Tool: UiPath Studio
- Input: Microsoft Excel
- Processing: Word Document & PDF Activities
- Communication: SMTP/Outlook for Email Automation
