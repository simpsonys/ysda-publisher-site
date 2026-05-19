# YSDA Publisher Site

This repository contains generated static web output from YSDA Publisher.

Source/tool repository: simpsonys/marktl
Generated content only. Do not edit generated HTML directly unless hotfixing publish output.

## Local preview

python3 -m http.server 8082 -d .

## Publish safety

This site should only be updated from a publish package that passed:
- blockedCount = 0
- publish:check
- human review of safety-report.html
