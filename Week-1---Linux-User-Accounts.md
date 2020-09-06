# Week 1 - Linux User Accounts

## Steps to be done before setting up accounts
* vim /etc/login.defs
** Change the "PASS_MAX_DAYS = 90"
** Change the "PASS_MIN_DAYS = 14"
** Change the "PASS_WARN_AGE = 7"
* vim /etc/default/useradd
** SHELL=/bin/bash
** INACTIVE=0
** SKEL=/etc/skel

## Steps to do.
* mkdir /etc/skel/Pictures
  mkdir /etc/skel/Documents 
  mkdir /etc/skel/Downloads
* useradd testuser -m -d /home/testuser -k /etc/skel/ -s /bin/bash
* chmod 700 /home/testuser

## Next is to change this login.defs file.
* vim /etc/login.defs
** Change the "PASS_MAX_DAYS = 90"
** Change the "PASS_MIN_DAYS = 14"
** Change the "PASS_WARN_AGE = 7"
** chage -I 90 testuser

*Next reboot


## Second user 
* useradd test2 -m -d /home/test2
