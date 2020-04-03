Welcome to the ec2-WireGuard wiki!

# WireGuard介绍及客户端配置使用教程

### 基于centOS安装wireguard 
参照：http://www.jouypub.com/2019/2def085af76314e431e38793dc1b65f0/

    安装脚本：https://raw.githubusercontent.com/atrandys/wireguard/master/wireguard_install.sh
    安装命令：yum install -y wget && wget https://raw.githubusercontent.com/atrandys/wireguard/master/wireguard_install.sh 
    && chmod +x wireguard_install.sh && ./wireguard_install.sh

    echo "1. 升级系统内核"
    echo "2. 安装wireguard"
    echo "3. 升级wireguard"
    echo "4. 卸载wireguard"
    echo "5. 显示客户端二维码"
    echo "6. 增加用户"
    echo "0. 退出脚本"
    echo
    read -p "请输入数字:" num

### 显示客户端，生成二维码
    qrencode -s8 -o /etc/wireguard/wg0_client.png < /etc/wireguard/client.conf