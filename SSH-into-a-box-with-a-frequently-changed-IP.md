thanks @Jianing Yang

为防止MITM工具，openSSH 会保存服务器的 Host Key 以便在下次登录的时候进行认证。但是对于我们这种经常重装虚拟机的场景，我们会发现每次重装之后虚拟机的Host Key会被重新生成一次。导致我们要频繁删除 .ssh/known_hosts 文件或者是该文件里面对应的 Host Key. 如果不考虑 MITM 的情况，这个问题还有一个更方便的解法，就是把 known_hosts 文件定向到 /dev/null. 举例来说，比如我们想要在登录192.168.122.0/24 网段的虚拟机时不要验证 Host Key 就可以用如下配置：

```
Host 192.168.100.*
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
```

这里特别注意下 UserKnownHostsFile的重要性。如果没有这个配置，虽然第一次登录不验证 Host Key，但是后续的登陆还是会验证的。

thanks @Denny Zhang

```
ssh -o StrictHostKeyChecking=no root@192.168.122.3
```

or [http://serverfault.com/questions/193631/ssh-into-a-box-with-a-frequently-changed-ip](http://serverfault.com/questions/193631/ssh-into-a-box-with-a-frequently-changed-ip)

thanks @Asias He

```
ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no user@ip
```