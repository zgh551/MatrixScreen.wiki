



# 参考文献
1. [官方esp-touch文档](https://www.espressif.com.cn/sites/default/files/documentation/esp-touch_user_guide_cn.pdf)
2. [微信介绍smartconfig](https://cloud.tencent.com/document/product/1081/48405)
3. [smartconfig协议介绍](https://www.imsry.cn/posts/bf40eeb6.html)
4. [wifi一键配网smartconfig原理及应用](https://blog.csdn.net/flyingcys/article/details/49283273)

# 配网过程
1. 获取ap_ssid, ap_Bssid, ap_password, local_ip
2. generate Guide Code;
3. generate Datum Code;
1. 建立UDP服务，客户端往 `255.255.255.255:7001`发送

# 数据格式
## Guide Code
| Sequence | Data Lenght |
| --- | --- | 
|  1  | 515 | 
|  2  | 514 |
|  3  | 513 |
|  4  | 512 |

- 8ms send one udp data package;
- continued send 2s;

