---
title: "Quick start: deploy and sign in"
---
# Quick start: deploy and sign in

[Documentation home](README.md) · [Version française](fr/QUICKSTART.md)

> **Validation status:** The configuration below was tested on a VM created from the Azure Compute Gallery image, not on a VM deployed from a Marketplace preview. The Marketplace deployment path, including its ability to supply the network and cloud-init settings, still needs validation. Do not treat this guide as a validated Marketplace deployment procedure.

## Before you start

- An Azure subscription, permissions and regional quota for the VM, network and disks. The tested VM size is `Standard_D2s_v4`; retain the included 256 GiB data disk at LUN 0.
- Two distinct, publicly resolvable fully qualified domain names: one for staff and one for the public interface. The tested setup uses one NIC with two private IP configurations, each mapped to a separate static public IP and DNS name.
- The two private IP addresses and the subnet prefix length actually assigned to the NIC. Confirm the subscription's multi-IP feature, quotas and networking prerequisites before deployment.
- An email address for Let's Encrypt certificate notices and outbound access to DNS and the ACME service.
- An approved, restricted administrative access method, such as Azure Run Command. The tested deployment creates no inbound SSH rule. If SSH is needed, authorize and restrict it separately.

The VM, disks, public IPs and traffic may incur Azure charges.

## Prepare the network and first-boot configuration

1. Prepare the NIC, private IP configurations, public IPs and DNS names before the VM's first boot. Point each name at its corresponding public IP. Verify public DNS resolution and routing.
2. Allow inbound TCP **80** for the HTTP-01 challenge and redirects, including future certificate renewals. Allow TCP **443** only from the networks that need access; the tested configuration restricts it to the testing source. Apply appropriate network security rules and verify access to both endpoints.
3. Supply the following **cloud-init custom data at VM creation**. Replace every placeholder with the actual deployment values; the prefix length is an integer, not a quoted string. Do not place passwords, keys or other secrets in custom data.

   ```yaml
   #cloud-config
   write_files:
     - path: /etc/archivesspace/https-production.json
       owner: root:root
       permissions: '0640'
       content: |
         {"staff_domain":"<staff-fqdn>","public_domain":"<public-fqdn>","acme_email":"<acme-email>"}
     - path: /etc/archivesspace/network.json
       owner: root:root
       permissions: '0640'
       content: |
         {"primary_private_ip":"<primary-ip>","secondary_private_ip":"<secondary-ip>","prefix_length":<prefix-length>}
   ```

The HTTPS file must contain exactly the three shown fields, with two different domain names. The network file describes the NIC's existing primary and secondary private IPv4 addresses in the same subnet; it does not create Azure NIC configurations or public IPs. The guest uses it to configure the secondary address. This two-IP topology is the tested configuration, not a general Microsoft requirement; other topologies and Marketplace deployment options remain to be validated.

## First boot and HTTPS

Azure provisioning success does not mean ArchivesSpace or HTTPS is ready. Allow time for database and search initialization, application health checks and certificate issuance. From the VM, using your approved administrative access, inspect both services:

```bash
sudo systemctl status archivesspace-firstboot.service
sudo systemctl status archivesspace-certbot.service
sudo systemctl status certbot.timer
```

Check that initialization and certificate issuance completed successfully, then verify both HTTPS addresses from an authorized client. A reboot can cause the one-time first-boot service to be skipped because initialization already completed; consult its journal and the initialization marker `/srv/archivesspace-data/archivesspace/.initialized` when interpreting its status.

If a service fails, inspect the relevant journal without sharing secrets:

```bash
sudo journalctl -u archivesspace-firstboot.service
sudo journalctl -u archivesspace-certbot.service
```

Check disk mounting, the supplied configuration, DNS, HTTP-01 access and outbound connectivity as appropriate. Correct the cause before retrying. Do not blindly restart first boot after initialization: its script is removed after successful completion. If certificate issuance failed, after correcting its cause reset and start `archivesspace-certbot.service`, then verify both HTTPS endpoints and the renewal timer.

## Sign in and secure the administrator account

1. On the new VM, use approved root access to read `/root/archivesspace-initial-admin-password`. The password is generated for that VM. Do not put it in custom data, command arguments, screenshots, logs or support requests.
2. Open `https://<staff-fqdn>/` and sign in with the initial ArchivesSpace administrator account.
3. Change the password in the staff interface, verify the new login and only then delete the initial password file.
4. Open `https://<public-fqdn>/` and check the public interface. Use fictional data for any initial test records.

## Check the result

- [ ] First boot completed and the data disk is mounted.
- [ ] Both HTTPS names resolve correctly and present a trusted certificate.
- [ ] `certbot.timer` is active and TCP 80 remains reachable for renewal.
- [ ] The administrator password has been changed, verified and the initial file deleted.

## References

- [ArchivesSpace documentation](https://docs.archivesspace.org/)
- [Support](SUPPORT.md)
