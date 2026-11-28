---
title: "Quick start: deploy and sign in"
---
# Quick start: deploy and sign in

[Documentation home](README.md) · [Version française](fr/QUICKSTART.md)

## Before you start

- An Azure subscription and permission to create a VM from the plan "Standard (single node)".
- Two **different** fully qualified DNS names (one for the staff interface, one for the public interface) that you can point to the VM public IP address.
- A contact email address for Let's Encrypt certificate notices.
- A way to reach the VM as an administrator. The image creates **no inbound SSH rule**; use an approved, restricted method such as Azure Run Command or a temporary rule limited to your address.

## Deploy

1. Create the VM from the offer with size `Standard_D2s_v4` and keep the 256 GiB data disk.
2. Allow inbound TCP **80** and **443**. Port 80 is required for certificate issuance.
3. Provide the HTTPS settings through cloud-init, in the file `/etc/archivesspace/https-production.json`:

   ```json
   {
     "staff_domain": "staff.example.org",
     "public_domain": "archives.example.org",
     "acme_email": "admin@example.org"
   }
   ```

   All three fields are required and the two names must differ.
4. Point both DNS names to the VM public IP address.

## First boot

The first start initializes the database and the search index, then checks the staff, public and OAI-PMH interfaces. Wait for it to finish:

```bash
systemctl status archivesspace-firstboot.service
```

If it fails, read `journalctl -u archivesspace-firstboot.service`, then run:

```bash
systemctl reset-failed archivesspace-firstboot.service
systemctl start archivesspace-firstboot.service
```

This does not reformat the data disk or regenerate existing secrets.

## Sign in and secure the administrator account

1. As root on the VM, read the initial administrator password from `/root/archivesspace-initial-admin-password`. Never paste it into tickets, logs or command arguments.
2. Open `https://<staff_domain>/` and sign in as the administrator.
3. Change the password in the staff interface, check that the new password works, then delete the initial password file.
4. Open `https://<public_domain>/` to see the public interface.

## Check the result

- [ ] The first-boot service finished successfully.
- [ ] Both HTTPS addresses show a trusted certificate.
- [ ] The administrator password has been changed and the initial file deleted.

## References

- [ArchivesSpace documentation](https://docs.archivesspace.org/)
- [Support](SUPPORT.md)
