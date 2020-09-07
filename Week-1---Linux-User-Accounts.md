# Week 1 - Linux User Accounts

## Steps to be done before setting up accounts
* vim /etc/login.defs
* Change the "PASS_MAX_DAYS = 90"
* Change the "PASS_MIN_DAYS = 14"
* Change the "PASS_WARN_AGE = 7"
* vim /etc/default/useradd
* SHELL=/bin/bash
* INACTIVE=0
* SKEL=/etc/skel

## Steps to do.
* mkdir /etc/skel/Pictures
* mkdir /etc/skel/Documents 
* mkdir /etc/skel/Downloads
* useradd testuser -m -d /home/testuser -k /etc/skel/ -s /bin/bash
* chmod 700 /home/testuser

## Next is to change this login.defs file.
* vim /etc/login.defs
* Change the "PASS_MAX_DAYS = 90"
* Change the "PASS_MIN_DAYS = 14"
* Change the "PASS_WARN_AGE = 7"
* chage -I 90 testuser

*Next reboot


## Second user 
* useradd test2 -m -d /home/test2

# Password Hardening

* cp /etc/pam.d/common-password /root/common-password.orig

* password        requisite                       pam_pwquality.so retry=3 minlen=8 maxrepeat=3 \
                                                                        ucredit=-1 lcredit =-1 \
                                                                        dcredit=-1 ocredit=-1 \
                                                                        gecoscheck=1 reject_username \
                                                                        enforce_for_root

* cp /etc/pam.d/common-auth /root/common-auth.orig

* Pam Tally for account lockouts

* auth    required                        pam_tally2.so onerr=fail deny=5 unlock_time=600 audit

### Differnt results?
Sep  7 02:38:23 daniel-sourdiff-cont sshd[47341]: Failed password for daniel.sourdiff from ::1 port 52786 ssh2
Sep  7 02:38:34 daniel-sourdiff-cont sshd[47341]: message repeated 2 times: [ Failed password for daniel.sourdiff from ::1 port 52786 ssh2]
Sep  7 02:38:44 daniel-sourdiff-cont sshd[47385]: Accepted password for daniel.sourdiff from ::1 port 52788 ssh2

### vim /etc/hosts.allow
* sshd: allow 192.168.1.2 192.168.100. 10.237.237.117 [::1]
### vim /etc/hosts.deny
* ALL : ALL

## results
root@daniel-sourdiff-cont:~# egrep -i "refused connect from" /var/log/auth.log
Sep  7 03:02:29 daniel-sourdiff-cont sshd[50307]: refused connect from localhost (::1)
