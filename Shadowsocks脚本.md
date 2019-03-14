系统支持：CentOS 6+，Debian 7+，Ubuntu 12+

要求内存：≥128M

服务器端口：自己设定（如不设定，默认从 9000-19999 之间随机生成）

密码：自己设定（如不设定，默认为 teddysun.com）

加密方式：自己设定（如不设定，Python 和 libev 版默认为 aes-256-gcm，R 和 Go 版默认为 aes-256-cfb）

协议（protocol）：自己设定（如不设定，默认为 origin）（仅限 ShadowsocksR 版）

混淆（obfs）：自己设定（如不设定，默认为 plain）（仅限 ShadowsocksR 版）

备注：脚本默认创建单用户配置文件，如需配置多用户，请手动修改相应的配置文件后重启即可。

root用户登录.运行以下命令：
wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-all.sh
chmod +x shadowsocks-all.sh
./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log

(安装完成后，脚本提示如下)
Congratulations, your_shadowsocks_version install completed!
Your Server IP        :your_server_ip
Your Server Port      :your_server_port
Your Password         :your_password
Your Encryption Method:your_encryption_method

Your QR Code: (For Shadowsocks Windows, OSX, Android and iOS clients)
 ss://your_encryption_method:your_password@your_server_ip:your_server_port
Your QR Code has been saved as a PNG file path:
 your_path.png

Welcome to visit:https://teddysun.com/486.html
Enjoy it!

[卸载方法]

若已安装多个版本，则卸载时也需多次运行（每次卸载一种）

使用root用户登录，运行以下命令：

./shadowsocks-all.sh uninstall


