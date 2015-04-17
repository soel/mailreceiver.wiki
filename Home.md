```
kanbara@ubuntu-kanbara:~$ cat /etc/aliases
# See man 5 aliases for format
postmaster:    root

kanbara: "| /home/kanbara/.rbenv/shims/ruby /home/kanbara/project/program/mailreceiver/bin/rails runner 'UserMailer.receive STDIN.read'"
```

sqlite3 でテストする場合はパーミッションに注意