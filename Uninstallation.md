## Uninstall

Remove the installed `acme-esxi` package via SSH:

```bash
$ esxcli software vib remove -n acme-esxi
Removal Result
   Message: Operation finished successfully.
   Reboot Required: false
   VIBs Installed:
   VIBs Removed: natethesage_bootbank_acme-esxi_1.0.0-0.0.0
   VIBs Skipped:
```

This action will purge `acme-esxi`, undo any changes to system files (cronjob and port redirection) and finally call `/sbin/generate-certificates` to generate and install a new, self-signed certificate.