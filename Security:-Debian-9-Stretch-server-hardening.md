## No ssh access for root
/etc/ssh/sshd_config
-PermitRootLogin yes
+PermitRootLogin no

systemctl restart sshd
