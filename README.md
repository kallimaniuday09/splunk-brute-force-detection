# Brute-Force Login Detection using Splunk

## Objective
Detect IP addresses with repeated failed logins using Splunk SPL,
visualize them, create an alert, and document the incident.

## Tools
Splunk Enterprise, SPL

## Dataset
logins.csv - small practice dataset I created (10 login events).

## Steps
1. Uploaded logins.csv into Splunk
2. Searched failed logins: source="logins.csv" status=failed
3. Counted failures per IP using stats count by ip
4. Created detection rule: where count > 3
5. Built a bar-chart dashboard and a scheduled alert
6. Investigated the suspicious IP and wrote an incident report

## Findings
IP 10.0.0.5 had 6 failed logins in about 5 minutes targeting
users "ravi" and "admin". No successful login from this IP.
Looks like a password-guessing (brute-force) attack.

## Recommended Actions
Block the IP, reset passwords, enable MFA, add rate limiting.

## Files
- logins.csv - dataset
- queries.txt - all SPL queries used
- Incident_Report.pdf - incident report
- screenshots/ - search result, chart, alert

## Note
This project uses sample data created for learning purposes.
