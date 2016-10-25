## Maintenance module test process (draft version)
### Process
### Investigating (Suggestion)
### Find evidence(spec or others) to proof it is a issue
    1.If yes, go to next step; But sometimes the spec is not described clearly, it is need to take more time for confirming with spec author.
    2.If no, just close this issue
### Find the root cause
### Reproduce/Debug
### Svn history
### Analysis logs
…
### Fixing
### Modify codes to fix the issue
### Run code analysis with FindBugs, CheckStyle, KlocWork (all available analysis tool required in UICA)
### Run Junits if available
### MT – mainly check if the changes affect other functionality
### Review own’s codes, check the caller places (CTRL + ALT + H)
### Check the related functionality according to bug/pronto description. Using associate method.
### e.g.        button enable/disable and menuitem enable/disable
###             Prevalidation show/not show
###             Online/offline
###             Properties view/site info
###             Report/ site info
###             Icon size issue
###             WN/FD/TD
### Welcome to supplement
### Test integrated mode (both BTS and TRS) when change following areas (alarm, event ...).
### Simple checklist
### If bug strongly related to some NF checklist, to run through NF checklist is also preferred
### Think more about noise factor and unexpected output
### Check the inheritance branches if necessary. (CTRL + T)
### Check all the needed branches if necessary.
### Here needed means we should follow up our UICA correction policy
### Components relationships for open branches and maintainance branches in SVN Branches wiki page can be for your information