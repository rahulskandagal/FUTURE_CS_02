# FUTURE_CS_02 – Phishing Email Detection & Awareness System

## Internship
- Organization: Future Interns
- Domain: Cyber Security
- Task: Task 2 – Phishing Email Detection & Awareness System
- Intern: Rahul S Kandagal

## Project Overview
This educational project demonstrates how common phishing warning signs can be identified in email content. The demonstration accepts a sender address, subject, and message body, then displays a preliminary classification: SAFE, SUSPICIOUS, or PHISHING.

The project is intended for learning and awareness. It is not a production email-security product and cannot verify the identity of a sender or guarantee that a message is safe.

## Objectives
- Recognize suspicious sender addresses and unfamiliar domains.
- Identify urgent or threatening language.
- Detect requests for passwords, OTPs, banking details, or other sensitive information.
- Notice unexpected prizes and suspicious links.
- Communicate basic safe-handling recommendations.

## Files and Folders
```text
FUTURE_CS_02/
├── README.txt
├── phishing_email_detection.html.txt
├── Email_Samples/
│   ├── Email_1_Safe.txt
│   ├── Email_2_Suspicious.txt
│   └── Email_3_Phishing.txt
├── Header_Analysis/
├── Evidence/
└── Reports/
    └── FUTURE_CS_02_Phishing_Email_Detection_Report.pdf
```

## How to Run the HTML Demonstration
1. Download `phishing_email_detection.html.txt`.
2. Make a copy and rename the copy to `phishing_email_detection.html`.
3. Open the `.html` file in a modern web browser.
4. Enter a fictional or authorized test email sender, subject, and body.
5. Select **Analyze Email** to view the educational result.

The original `.txt` file is provided so the HTML source can be viewed or uploaded as text. Rename a copy to `.html` to run it in a browser.

## Classification Notes
- **SAFE:** No warning indicators were found by the simple rules. This does not prove that the email is legitimate.
- **SUSPICIOUS:** One or more warning indicators were found; verify the sender through an independent trusted channel.
- **PHISHING:** Multiple strong warning indicators were found. Treat the message as potentially malicious and report it through the appropriate channel.

## Important Limitations
- The demonstration uses simple keyword and pattern rules.
- It may produce false positives and false negatives.
- It does not inspect real email headers, attachments, or the destination of links.
- It does not verify SPF, DKIM, or DMARC.
- A displayed score is only a demonstration score, not a verified security rating.
- Never enter real passwords, OTPs, banking information, or private email content into a demo.
- Do not click suspicious links or open unexpected attachments.

## Evidence to Add
Add genuine screenshots of:
1. The sample email files.
2. The detection system homepage.
3. A safe sample analysis.
4. A suspicious sample analysis.
5. A phishing sample analysis.
6. Header analysis, if genuine raw headers were available and safely analyzed.

## Disclaimer
This project is for educational and internship purposes only. Use fictional samples or emails you are authorized to analyze. The classifications are preliminary and must not be treated as proof of sender identity or malicious activity.
