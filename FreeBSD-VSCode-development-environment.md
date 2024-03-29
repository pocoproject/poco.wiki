There are few specifics for FreeBSD development:

- default compiler is `clang++`
- default build system is `make`; pkg install `gmake` and make it default
- ssh key authentication requires (besides being enabled in `sshd` config) `~/.ssh` on the server to have [[rwx------] permissions](https://serverfault.com/questions/1157123/freebsd-user-has-no-permission-on-ssh-directory?noredirect=1#comment1513754_1157123)
- to connect VSCode, enable [Linux compatibility mode](https://www.gaelanlloyd.com/blog/how-to-connect-visual-studio-code-to-freebsd-servers)
- TODO: clang debugging