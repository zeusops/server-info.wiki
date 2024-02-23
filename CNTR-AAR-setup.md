# completely outdated, not in use right now

CNTR version v1.1.0

## poseidon

### data

- cntr data located at `C:\server\cntr-data`, shared over smb
  - created a windows user cntr-client with password saved in BitWarden
  - the user has read access to cntr-data, nothing more (both ntfs perms and smb perms)

### arma

- `cntr_exporter_x64.dll` located in Arma root (`C:\server\arma3`)
- config in `link/userconfig/cntr`
  - enabled ace, enabled auto-capture on mission end
- mod in `mods/server/@cntr`
  - defined in `servers/main.sh`, `SERVERMODS`

## hades

- CNTR web player at `/var/www/aar.zeusops.com/httpdocs`
- maps taken from zeus.zeusops.com backup
- cntr-data mounted over smb from poseidon to `/var/www/aar.zeusops.com/httpdocs/data`
  - mount defined in fstab
  - cntr-client credentials in `/root/cntr-credentials`
  - `ufw route allow in on br0 from 116.202.240.158 to 116.202.240.134 port 445 proto tcp`
    - allow smb hades->poseidon only