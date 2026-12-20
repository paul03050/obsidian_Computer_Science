多域名通用型 SSL（MDC / UCC / Multi-Domain SAN）填 CSR 的核心原則只有一句：**CSR 裡先放「主網域」與基本組織資訊，其餘網域（含萬用字元、裸域、子網域）主要在 CA 申請頁或主機設定檔的 SAN 補齊**。

  

多數面板或 OpenSSL 產生的標準 CSR **無法直接把所有 SAN 完整寫進通用欄位**，所以不要想著「只靠填滿 CSR 欄位就搞定多域名」。

  

## 1. CSR 欄位怎麼填

|**欄位**|**填法建議**|**說明**|
|---|---|---|
|**CN（Common Name）**|填**主要網域**，例如 `example.com` 或 `[www.example.com](https://www.example.com)`|只能放一個主機名稱；不要塞逗號、空格或多個網域。|
|**C（Country）**|`TW`|兩碼國家代碼（若面板強制必填）。|
|**S / ST（State）**|`Taipei`|縣市／州省（OV/EV 建議對齊登記資料；DV 可依面板要求）。|
|**L（Locality）**|`Zhongshan District` 或 `Taipei`|行政區／城市。|
|**O（Organization）**|OV/EV 填公司登記名稱；DV 可留空或填品牌名|企業驗證務必與核發資料一致，避免退件重產。|
|**OU / emailAddress**|通常留空|現代 CA 多半忽略，不建議當作驗證依據。|

## 2. 產生 CSR 的兩種常見做法

### 做法 A：用主機／控制台（Plesk、cPanel、IIS 等）產生

1. 在面板建立 CSR 時，**Domain name / CN** 填第一個主網域（例如 `example.com`）。
    
2. 其他網域先留到**向 CA 提交申請／簽發畫面**時，在 **SAN（Subject Alternative Name）** 逐一輸入（例如 `[www.example.com](https://www.example.com)`、`shop.example.org`、`*.api.example.com`）。
    
3. **私鑰（Private Key）** 務必留在同一台主機或妥善備份，核發後才能配對安裝。
    

### 做法 B：用 OpenSSL 帶 SAN 產生（適合自管主機或嚴格檢核的 CA）

若 CA 要求 CSR 本身就內含 `subjectAltName` 擴充欄位，可用設定檔指定（不要只依賴 `-subj` 的 `/CN=`）：

Ini, TOML

```
[req]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[dn]
C  = TW
ST = Taipei
L  = Taipei
O  = Example Corp
CN = example.com

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = example.com
DNS.2 = www.example.com
DNS.3 = shop.example.org
DNS.4 = *.api.example.com
```

Bash

```shell
openssl req -new -newkey rsa:2048 -nodes \
  -keyout example.key \
  -out example.csr \
  -config csr_san.cnf
```

## 3. 多域名通用型最常卡關的 4 件事

1. **以 CA 申請頁的 SAN 為準**：很多 CA 即使你 CSR 裡有寫 SAN，最終仍會以訂單／簽發頁勾選或輸入的網域名單為準；兩邊不一致時容易被要求重填。
    
2. **包含裸域與萬用字元的差異**：若多域名裡有 `*.example.com`，通常不會自動包含 `example.com`，需要另外列進 SAN。
    
3. **驗證方式要涵蓋全部網域**：只要 SAN 清單裡多一筆網域，DNS（TXT/CNAME）或 HTTP 驗證就得全部通過，缺一筆都會卡簽發。
    
4. **跨不同單位／系統別硬塞同一張**：多域名通用型適合共用同一組維運與私鑰的站台；若不同子系統由不同團隊管理，分開簽發通常比共用一張更安全。