# Case 01: Theo dõi việc dùng sudo trên Kali

## Tình huống
Ngày 30/12/2026, tôi chạy một số lệnh bằng `sudo` trên máy Kali
trong lab, có một lần nhập sai mật khẩu, rồi đọc log để tìm dấu vết.

## Lệnh dùng để xem log
`sudo journalctl -t sudo -n 20 --no-pager`

Lệnh hiển thị 20 dòng log gần nhất của `sudo`.

## Dòng thời gian


```
Dec 30 23:22:38 kali sudo[13543]: gkr-pam: unable to locate daemon control file
Dec 30 23:22:38 kali sudo[13543]: gkr-pam: stashed password to try later in open session
Dec 30 23:22:38 kali sudo[13543]:     kali : TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/cat /etc/shadow
Dec 30 23:22:38 kali sudo[13543]: pam_unix(sudo:session): session opened for user root(uid=0) by kali(uid=1000)
Dec 30 23:22:38 kali sudo[13543]: pam_unix(sudo:session): session closed for user root
Dec 30 23:28:17 kali sudo[16338]: pam_unix(sudo:auth): authentication failure; logname=kali uid=1000 euid=0 tty=/dev/pts/0 ruser=kali rhost=  user=kali
Dec 30 23:28:23 kali sudo[16338]: gkr-pam: unable to locate daemon control file
Dec 30 23:28:23 kali sudo[16338]: gkr-pam: stashed password to try later in open session
Dec 30 23:28:45 kali sudo[16629]:     kali : TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/journalctl -t sudo -n 10
Dec 30 23:28:45 kali sudo[16629]: pam_unix(sudo:session): session opened for user root(uid=0) by kali(uid=1000)
Dec 30 23:28:58 kali sudo[16629]: pam_unix(sudo:session): session closed for user root
Dec 30 23:33:32 kali sudo[18939]:     kali : TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/timedatectl set-timezone Asia/Ho_Chi_Minh
Dec 30 23:33:32 kali sudo[18939]: pam_unix(sudo:session): session opened for user root(uid=0) by kali(uid=1000)
Dec 30 23:33:32 kali sudo[18939]: pam_unix(sudo:session): session closed for user root
Dec 30 23:33:46 kali sudo[19060]:     kali : TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/journalctl -t sudo -n 20 --no-pager
Dec 30 23:33:46 kali sudo[19060]: pam_unix(sudo:session): session opened for user root(uid=0) by kali(uid=1000)
```


## Kết luận
- User `kali` đã dùng quyền root để đọc `/etc/shadow`, file chứa hash mật khẩu. Có một lần xác thực thất bại là có chủ đích.
- Vì thời điểm và số lần tôi thực hiện các lệnh trùng khớp với log nên không có dấu hiệu đáng ngờ.


## Điều chưa rõ
PID 16338 không có dòng `COMMAND` sau lần nhập sai. Chưa xác định
được nguyên nhân.

## Điều học được
- Dùng PID để phân biệt các session.
- Đọc được một số nội dung quan trọng của log để biết ai làm gì, lúc nào, với file nào.
