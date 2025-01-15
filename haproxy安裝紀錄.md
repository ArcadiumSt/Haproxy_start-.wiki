# HAProxy 安裝與設定指南

## 目錄
- [安裝步驟](#安裝步驟)
- [基本設定](#基本設定)
- [服務管理](#服務管理)
- [進階設定](#進階設定)

## 安裝步驟

### 1. 安裝 HAProxy
```bash
sudo apt-add-repository ppa:vbernat/haproxy-1.7
sudo apt-get update
sudo apt-get install haproxy
```

### 2. 檢查安裝是否成功
```bash
haproxy -v
```

### 3. 查看設定檔案
```bash
cat /etc/haproxy/haproxy.cfg
```

### 4. 建立haproxy日誌檔案

```bash
# 建立log寫入檔案
sudo touch /var/log/haproxy.log
sudo chown syslog:adm /var/log/haproxy.log
sudo chmod 640 /var/log/haproxy.log

# 重啟log服務
sudo systemctl restart rsyslog
```
## 基本設定

### 5. 基礎設定範例
```bash
frontend http_front
    bind 0.0.0.0:80
    bind 161.202.22.62:80
    mode http
    default_backend web_backend

backend web_backend
    balance roundrobin
    server web1 127.0.0.1:8081 check
    server web2 127.0.0.1:8082 check
```

### 負載平衡策略說明
- `balance roundrobin`：輪詢（預設）
- `balance leastconn`：最少連線優先
- `balance source`：依來源 IP 分配

## 服務管理

### 5. 服務控制命令
```bash
# 啟動 HAProxy
sudo systemctl start haproxy

# 停止 HAProxy
sudo systemctl stop haproxy

# 重新啟動 HAProxy
sudo systemctl restart haproxy

# 重新載入設定
sudo systemctl reload haproxy

# 檢查設定檔語法
haproxy -c -f /etc/haproxy/haproxy.cfg

# 檢查服務狀態
sudo systemctl status haproxy

# 設置開機自啟
sudo systemctl enable haproxy
```


## 進階設定

### ACL 設定範例
```bash
frontend http_front
    bind *:80
    acl is_api path_beg /api
    use_backend api_backend if is_api
    default_backend web_backend
```

### SSL 設定範例
```bash
frontend https_front
    bind *:443 ssl crt /etc/ssl/private/example.com.pem
    mode http
    default_backend web_backend
```

### 健康檢查設定
```bash
backend web_backend
    option httpchk GET /health
    http-check expect status 200
    server web1 127.0.0.1:8081 check inter 2000 rise 2 fall 3
```

### 會話保持
```bash
backend web_backend
    cookie SERVERID insert indirect nocache
    server web1 127.0.0.1:8081 cookie server1 check
```

### 統計頁面設定
```bash
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:password
```

## 常見問題排解

### 1. 服務無法啟動
檢查步驟：
```bash
# 檢查語法
haproxy -c -f /etc/haproxy/haproxy.cfg

# 檢查日誌
sudo tail -f /var/log/haproxy.log

# 檢查端口
sudo netstat -tulpn | grep haproxy
```

### 2. 連線問題
```bash
# 測試後端服務器連通性
curl -I http://backend-server:port

# 檢查 HAProxy 狀態
sudo systemctl status haproxy
```

## 效能優化建議

### 1. 全域設定
```bash
global
    maxconn 50000
    nbproc 4
    cpu-map auto:1/1-4 0-3
```

### 2. 超時設定
```bash
defaults
    timeout connect 5s
    timeout client 50s
    timeout server 50s
```

## 安全性建議

1. 限制管理介面存取
```bash
frontend stats
    bind *:8404
    acl internal_networks src 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16
    http-request deny unless internal_networks
```

2. 啟用 TLS 1.2/1.3
```bash
frontend https_front
    bind *:443 ssl crt /path/to/cert.pem alpn h2,http/1.1
    ssl-default-bind-options no-sslv3 no-tlsv10 no-tlsv11
```

## 參考資源
- [HAProxy 官方文檔](http://www.haproxy.org/#docs)
- [HAProxy 配置手冊](http://cbonte.github.io/haproxy-dconv/)
