在情境 3（自架 Mail Server，MX 指向 `://example.com`）下，在 **Winmail Server** 安裝 SSL 憑證的核心關鍵是：**憑證網域必須申請 `://example.com`**（而不是只申請 `example.com`），並透過 Winmail 管理工具匯入與啟用。 [[1](https://www.winmail.cn/client/outlook2024/), [2](https://www.winmail.cn/faq/install/)]

以下是具體的操作步驟：

步驟一：準備正確網域與格式的憑證

- **憑證網域：** 申請 SSL 時，Common Name (CN) 或 SAN 必須包含 **`://example.com`**，這樣 Outlook、手機或 Webmail 連線時才不會跳出憑證名稱不符的警告。
- **DCV 網域驗證：** 因為情境 3 中 `://example.com` 已經有 A 紀錄指向你的伺服器，你可以選擇 **DNS 驗證**（在 DNS 新增 TXT 或 CNAME 紀錄），或是若 Winmail 的 Webmail（80 port）已對外開啟，也可使用 **HTTP 檔案驗證**。
- **憑證檔案格式：** Winmail 支援標準的 **PEM 格式**（包含公鑰憑證 `.crt`/`.pem`、中繼憑證 CA Bundle、私鑰 `.key`）或直接匯入 **PFX（`.pfx` / `.p12`）** 檔案（視 Winmail 版本而定，建議準備齊全）。

---

步驟二：在 Winmail 管理工具匯入憑證

1. 登入伺服器，開啟 **Winmail 管理工具**（Admin Console）。
2. 在左側選單進入：**系統設定** → **進階設定** → **SSL/TLS 憑證**（簡體介面為：`系统设置` → `高级设置` → `SSL/TLS证书`）。 [[1](https://www.winmail.cn/faq/install/)]
3. 點擊下方的 **匯入**（或「新建 / 導入憑證」）：
    - 若使用 **PEM 格式**：分別選取對應的「憑證檔案（包含中繼憑證鏈）」與「私鑰檔案（`.key`）」。
    - 若使用 **PFX 格式**：選取 `.pfx` 檔案並輸入匯出時設定的密碼。 [[1](https://www.winmail.cn/faq/install/)]
4. 匯入完成後，在列表中選取這張新憑證，點擊 **設為預設**（Set as Default）。 [[1](https://www.winmail.cn/faq/install/)]

---

步驟三：啟用加密服務並確認防火牆連接埠

憑證設為預設後，必須確認各郵件協定都已開啟 SSL/TLS，並在 Windows 防火牆與路由器放行對應連接埠（Port）： [[1](https://www.winmail.cn/docs/security/)]

|服務項目|加密協定|預設連接埠 (Port)|Winmail 設定位置|
|---|---|---|---|
|**SMTP（寄信）**|SSL/TLS (SMTPS)|`465`|系統設定 → 系統服務（勾選 SMTP SSL）|
|**SMTP（寄信）**|STARTTLS|`587` 或 `25`|系統設定 → SMTP 設定（建議勾選外發啟用 SSL/TLS）|
|**IMAP（收信）**|SSL/TLS (IMAPS)|`993`|系統設定 → 系統服務（勾選 IMAP SSL）|
|**POP3（收信）**|SSL/TLS (POP3S)|`995`|系統設定 → 系統服務（勾選 POP3 SSL）|
|**Webmail（網頁）**|HTTPS|`443`|系統設定 → 系統服務（勾選 HTTPS 服務）|

4. 完成後，重啟 Winmail 的相關服務（或直接在 Winmail 管理工具中停止再啟動系統服務），新憑證就會正式生效。 [[1](https://www.winmail.cn/faq/install/)]

---

補充提醒：將中繼憑證合併

如果你拿到的是「網站憑證（`://example.com.crt`）」與「中繼憑證（`ca_bundle.crt`）」分開的兩個檔案，匯入 Winmail 前，建議先用記事本把「網站憑證內容」放上面、「中繼憑證內容」貼在下面合併成同一個 `.crt` 檔再匯入，避免部分手機（如 iOS）在連線時因找不到中繼憑證鏈而報錯。 [[1](https://www.winmail.cn/client/ios/)]

如果你目前已經拿到憑證檔案，可以告訴我：

- 你手邊的**憑證副檔名**（例如 `.crt` + `.key`、`.pfx`，或是還沒申請）
- 你使用的 **Winmail 版本**

我可以幫你確認是否需要合併中繼憑證，或提供對應的匯入細節。


**可以，而且在申請 SSL 憑證時，填寫 `mail.example.com` 才是正確的寫法。**

上一則回覆中出現的 `://example.com` 是系統自動解析網址時產生的文字顯示錯誤（把 `mail.` 誤判並取代成了 `://`），在實際的 DNS 與 SSL 憑證設定中並不存在 `://` 這種格式。

兩者的實際差異與正確寫法

|**項目**|**`mail.example.com`**|**`://example.com`**|
|---|---|---|
|**代表意義**|**FQDN（完整網域名稱）**，純粹的主機名稱|**錯誤的格式**（混合了通訊協定符號 `://` 與主網域）|
|**申請 SSL 憑證（CSR / CN）**|**正確**，SSL 憑證只認純網域名稱|**不可用**，CA 憑證中心會直接拒絕核發|
|**設定 DNS（A / MX 紀錄）**|**正確**，用來指向主機 IP 與收信路徑|**不可用**，DNS 紀錄不能包含協定符號|
|**瀏覽器開 Webmail 時**|網址列輸入 `https://example.com`|瀏覽器無法解析此寫法|

申請與設定時的重點提醒

1. **產生 CSR 時的 Common Name (CN)：** 請直接填寫 **`mail.example.com`**，前後不要加 `https://`、`http://` 或斜線 `/`。
2. **客戶端設定時：** 當你在 Outlook、手機信箱設定 POP3 / IMAP / SMTP 伺服器位址時，也是填寫 **`mail.example.com`**，這樣才能與 SSL 憑證上的 CN 完全吻合。

如果你準備要開始產生 CSR 或驗證網域，可以告訴我：

- 你打算用 **Winmail 內建功能**還是 **OpenSSL / 網頁工具** 產生 CSR
- 預計使用的 **DCV 驗證方式**（DNS 驗證或 HTTP 驗證）

我可以提供對應的產生與設定步驟。