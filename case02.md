# Case 02: Thử nghiệm xâm nhập với máy chủ ubuntu

## Tình huống
1/1/2027, cố tình đăng nhập sai vào server ubuntu qua dịch vụ ssh với: 
  -lần 1 là nhập sai mật khẩu
  -lần 2 là nhập sai tên người dùng 
  -lần 3 là nhập đúng cả tên và mật khẩu

## Lệnh được sử dụng
`ssh longd@<ip server ubuntu>`
Lệnh yêu cầu đăng nhập vào server

`sudo journalctl -u ssh --since "15 min ago" --no-pager`
Lệnh đọc log từ dịch vụ ssh trong vòng 15p

## Log thu được thực tế

```
Jan 01 21:47:17 ubuntu-lab unix_chkpwd[2009]: password check failed for user (longd)
Jan 01 21:47:17 ubuntu-lab sshd-session[2004]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.236.128  user=longd
Jan 01 21:47:19 ubuntu-lab sshd-session[2004]: Failed password for longd from 192.168.236.128 port 34512 ssh2
Jan 01 21:47:47 ubuntu-lab sshd-session[2004]: Connection closed by authenticating user longd 192.168.236.128 port 34512 [preauth]
Jan 01 21:48:01 ubuntu-lab sshd-session[2014]: Invalid user admin from 192.168.236.128 port 54118
Jan 01 21:48:04 ubuntu-lab sshd-session[2014]: pam_unix(sshd:auth): check pass; user unknown
Jan 01 21:48:04 ubuntu-lab sshd-session[2014]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.236.128
Jan 01 21:48:06 ubuntu-lab sshd-session[2014]: Failed password for invalid user admin from 192.168.236.128 port 54118 ssh2
Jan 01 21:48:09 ubuntu-lab sshd-session[2014]: Connection closed by invalid user admin 192.168.236.128 port 54118 [preauth]
Jan 01 21:48:19 ubuntu-lab sshd-session[2016]: Accepted password for longd from 192.168.236.128 port 56852 ssh2
Jan 01 21:48:19 ubuntu-lab sshd-session[2016]: pam_unix(sshd:session): session opened for user longd(uid=1000) by longd(uid=0)
```

## Phân tích
-IP nguồn: 192.168.236.128
-Thời điểm 21:47:19 phát hiện đăng nhập thất bại từ người dùng longd với lí do sai mật khẩu
-Thời điểm 21:48:06 phát hiện đăng nhập thất bại từ người dùng admin với lí do sai tên người dùng
-Thời điểm 21:48:19 đăng nhập thành công từ người dùng longd
## Kết luận
Nếu đây là log thu được từ SOC, chưa có quá nhiều cơ sở để kết luận đây là 1 cuộc tấn công vì 2 dẫn chứng:
  -Thứ nhất, chỉ có 2 lần đăng nhập thất bại từ 1 địa chỉ ip
  -Thứ hai, ở lần đăng nhập đầu người dùng đã nhập đúng tên đăng nhập, lần 2 thì thử 1 tên đăng nhập phổ biến là admin, thời gian từ lần đăng nhập sai đầu tiên tới
  lần đăng nhập đúng chỉ kéo dài khoảng 1 phút
Dấu hiệu này giống 1 người dùng quên mật khẩu và đang dò lại tài khoản và mật khẩu, tuy nhiên, cần kiểm tra ip để xem đây có phải từ 1 ip quen của người dùng longd
và các lệnh nhập vào sau đó của longd có đáng nghi để tránh trường hợp may mắn hi hữu
Đánh giá mức độ nghi ngờ: thấp
Điều học được: đánh giá mức độ nghi ngờ qua log thu thập được
