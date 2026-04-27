litera d na końcu systemd sshd

PID - /proc/ directory

systemctl start ssh
systemctl status ssh
systemctl enable ssh To add OpenSSH to the SysV script to tell the system to run this service after startup, we can link it with the following command

systemctl list-units --type listing all services
journalctl -u ssh.service --no-pager logs

kill -l We can view all signals
ping -c 10 www.hackthebox.eu & 