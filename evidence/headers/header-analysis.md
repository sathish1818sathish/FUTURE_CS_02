# Email Header Analysis

## Project
Phishing Email Detection & Awareness System

## Objective
To investigate email header information and identify possible sender impersonation, authentication failures and suspicious email routing.

## Tools Used

1. Google Admin Toolbox Messageheader
2. MXToolbox Email Header Analyzer

## Header Fields Examined

| Header Field | Purpose |
|---|---|
| From | Displays the sender address |
| Return-Path | Identifies the return email address |
| Reply-To | Shows the reply destination |
| Received | Records mail server routing |
| SPF | Checks authorized sending servers |
| DKIM | Checks the email signature |
| DMARC | Evaluates domain authentication and alignment |

## Investigation Record

### Sample EMAIL-01

Original source: Pending actual sample collection

Sender: To be verified

SPF: Not tested

DKIM: Not tested

DMARC: Not tested

Received path: Not available

Findings: Header evidence not yet collected.

Classification: Pending investigation

## Header Analysis Notes

A failed SPF, DKIM or DMARC result can indicate a problem, but does not independently establish that an email is malicious.

A passing authentication result does not guarantee that the email content is trustworthy.

## Investigation Conclusion

Actual header analysis must be completed using the complete, authorized email headers. No authentication result should be reported without an actual analyzer result.

## Evidence Location

Store sanitized header screenshots in:

evidence/screenshots/

Store redacted header text in:

evidence/headers/