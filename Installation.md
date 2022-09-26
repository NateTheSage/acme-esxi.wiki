## Prerequisites

Before installing `acme-esxi`, ensure the following preconditions are met:

- Your server is publicly reachable over the Internet
- A _Fully Qualified Domain Name (FQDN)_ is set in ESXi. Something like `localhost.localdomain` will not work
- The hostname you specified can be resolved via A and/or AAAA records in the corresponding DNS zone
- If you're running a private CA, the CA is reachable and you have any certificates you may need bundled.

**Note:** As soon as you install this software, any existing, non Let's Encrypt certificate gets replaced!

## Install

`acme-esxi` can be installed via SSH or the Web UI (= Embedded Host Client).

### SSH on ESXi

```bash
$ wget -O /tmp/acme-esxi.vib https://github.com/NateTheSage/acme-esxi/releases/latest/download/acme-esxi.vib

$ esxcli software vib install -v /tmp/acme-esxi.vib -f
Installation Result
   Message: Operation finished successfully.
   Reboot Required: false
   VIBs Installed: natethesage_bootbank_acme-esxi_1.0.0-0.0.0
   VIBs Removed:
   VIBs Skipped:

$ esxcli software vib list | grep acme
acme-esxi  1.0.0-0.0.0  natethesage  CommunitySupported  2022-05-29

$ cat /var/log/syslog.log | grep acme
2022-05-29T20:01:46Z /etc/init.d/acme-esxi: Running 'start' action
2022-05-29T20:01:46Z /opt/acme-esxi/renew.sh: Starting certificate renewal.
2022-05-29T20:01:46Z /opt/acme-esxi/renew.sh: Existing cert for example.com not issued by Let's Encrypt. Requesting a new one!
2022-05-29T20:02:02Z /opt/acme-esxi/renew.sh: Success: Obtained and installed a certificate from Let's Encrypt.
```

### Web UI (= Embedded Host Client)

1. _Storage -> Datastores:_ Use the Datastore browser to upload the [VIB file](https://github.com/acme/acme-esxi/releases/latest/download/acme-esxi.vib) to a datastore path of your choice.
2. _Manage -> Security & users:_ Set the acceptance level of your host to _Community_.
3. _Manage -> Packages:_ Switch to the list of installed packages, click on _Install update_ and enter the absolute path on the datastore where your just uploaded VIB file resides.
4. While the VIB is installed, ESXi requests a certificate from Let's Encrypt. If you reload the Web UI afterwards, the newly requested certificate should already be active. If not, see the [Wiki](https://github.com/acme/acme-esxi/wiki) for troubleshooting.

### Optional Configuration

If you want to try out the script before putting it into production, you may want to test against the [staging environment](https://letsencrypt.org/docs/staging-environment/) of Let's Encrypt. Probably, you also do not wish to renew certificates once in 30 days but in longer or shorter intervals. Most variables of `renew.sh` can be adjusted by creating a `renew.cfg` file with your overwritten values.

`vi /opt/acme-esxi/renew.cfg`

For a non-default (i.e. private CA) configuration, you can also store your config file in `/etc/acme-esxi` and run `/sbin/auto-backup.sh` to persist your configuration.

`vi /etc/acme-esxi/renew.cfg`

```bash
# Request a certificate from the staging environment. This can also be set to a private CA.
DIRECTORY_URL="https://acme-staging-v02.api.letsencrypt.org/directory"
# Change your CA bundle if your CA is private, otherwise acme-tiny will complain about untrusted certs.
SSL_CERT_FILE="$LOCALDIR/ca-certificates.crt"
# Make sure to also change your OU, default is Let's Encrypt.
OU="O=Let's Encrypt"
# Set the renewal interval to 15 days
RENEW_DAYS=15
```
`/sbin/auto-backup.sh`

To apply your modifications, run `/etc/init.d/acme-esxi start`
