# Setup Commands

## Ubuntu AD Join Packages

```bash
sudo apt update
sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user -y
```

## DNS Tests

```bash
nslookup wins25.dental.lab 192.168.56.101
dig _ldap._tcp.dental.lab SRV @192.168.56.101
dig _kerberos._tcp.dental.lab SRV @192.168.56.101
```

## Discover Domain

```bash
realm discover dental.lab
```

## Join Domain

```bash
sudo realm join dental.lab -U 'Administrator@DENTAL.LAB' -v
```

## Verify Join

```bash
realm list
id Administrator@dental.lab
```
