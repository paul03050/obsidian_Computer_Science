**Inbound rules（輸入規則 / 入站規則）**是防火牆（Firewall）或雲端安全群組（Security Group）中，用來控制**「外部網路連線主動連進你的電腦、伺服器或內部網路」**的過濾條件。 [[1](https://www.tufin.com/blog/inbound-vs-outbound-firewall-rules-simplifying-network-security), [2](https://www.checkpoint.com/tw/cyber-hub/network-security/what-is-firewall/what-are-firewall-rules/), [3](https://www.cnblogs.com/junmm/p/19247613)]
簡單口訣：**「別人進來，我說了算」**。 [[1](https://www.cnblogs.com/junmm/p/19247613)]

1. 運作原理與預設邏輯

- **預設阻擋（Default Deny）：** 在 Windows 防火牆或大多數伺服器環境中，為了安全起見，輸入規則預設是**全部阻擋**的。如果沒有特別設定允許規則，外部設備就無法主動連線到你的主機。
- **例外情況：** 如果是你主動連出去（例如瀏覽網頁），對方回傳給你的資料封包會被視為「已建立連線的回應」，系統會自動放行，不需要額外設定 Inbound rules。 [[1](https://learn.microsoft.com/en-us/answers/questions/4626858/basic-microsoft-firewall-inbound-rules-question), [2](https://www.tufin.com/blog/inbound-vs-outbound-firewall-rules-simplifying-network-security), [3](https://www.cnblogs.com/junmm/p/19247613)]

2. 常見設定條件
設定一條 Inbound rule 時，通常會根據以下條件決定「允許（Allow）」或「封鎖（Block）」： [[1](https://www.checkpoint.com/tw/cyber-hub/network-security/what-is-firewall/what-are-firewall-rules/), [2](https://www.tufin.com/blog/inbound-vs-outbound-firewall-rules-simplifying-network-security)]

- **連接埠（Port）與協定（Protocol）：** 指定要開放哪種服務的通道（例如網站服務開放 TCP Port 80 或 443；遠端桌面開放 Port 3389）。
- **來源 IP 位址（Source IP）：** 限制只有特定 IP 才能連進來（例如只允許公司辦公室的 IP 透過 SSH 或 RDP 連線）。
- **程式（Program）：** 指定某個特定應用程式（如資料庫軟體、網站伺服器）可以接收外部連線。 [[1](https://www.tufin.com/blog/inbound-vs-outbound-firewall-rules-simplifying-network-security), [2](https://www.checkpoint.com/tw/cyber-hub/network-security/what-is-firewall/what-are-firewall-rules/)]

3. 常見應用場景

- **架設網站或郵件伺服器：** 必須在 Inbound rules 開放 HTTP (80)、HTTPS (443) 或 SMTP (25) 等連接埠，外部使用者才能連上你的網站或寄信給你。
- **遠端管理：** 開放 SSH (22) 或 RDP (3389) 讓管理員從遠端登入伺服器（通常會搭配來源 IP 限制以防駭客掃描）。
- **區域網路共享：** 開啟檔案與印表機共用，讓同一個區網內的其他電腦能存取你的資料夾。 [[1](https://www.tufin.com/blog/inbound-vs-outbound-firewall-rules-simplifying-network-security), [2](https://www.checkpoint.com/tw/cyber-hub/network-security/what-is-firewall/what-are-firewall-rules/)]

請問你目前是在哪個環境下設定或遇到問題？告訴我你的**作業系統或平台**（例如 Windows Server、Linux、AWS、Plesk 等）以及**想開放的服務**，我可以提供具體的設定步驟。


Inbound rules（輸入規則）與 Outbound rules（輸出規則）最大的差別在於「連線發起的方向」：==Inbound 控制外部主動連進來的流量，而 Outbound 則控制**本機主動連出去**的流量==。

核心差異比較

|比較項目|Inbound Rules（輸入規則 / 入站）|Outbound Rules（輸出規則 / 出站）|
|---|---|---|
|**流量方向**|**外部 → 本機**（別人找你）|**本機 → 外部**（你找別人）|
|**預設行為**|**預設阻擋（Block）**：不認識的連線一律擋在門外，確保安全。|**預設允許（Allow）**：本機程式想連網通常直接放行，方便日常使用。|
|**主要目的**|保護主機不被未經授權的外部連線入侵或掃描。|防止主機內的惡意程式偷偷將資料傳出去，或限制員工/程式存取特定外部網站。|
|**常見應用**|架設網站開放 Port 80/443、開放遠端桌面（RDP）、限制特定 IP 連入。|封鎖特定軟體自動更新、禁止伺服器連往未知的外部 IP、阻擋惡意軟體回傳資料。|

核心差異比較

容易混淆的觀念：「一問一答」算哪一種？
防火牆大多具備狀態檢測（Stateful Inspection）功能，判斷基準是「誰先起頭」：

1. **你用瀏覽器看網頁：** 因為是你主動連出去，這屬於 **Outbound**。對方網站回傳網頁資料給你時，防火牆知道這是你剛才請求的回應，會**自動放行**，不會被 Inbound rules 擋掉。
2. **別人的電腦連你的網站伺服器：** 因為是對方主動發起連線，這屬於 **Inbound**。你必須在 Inbound rules 開放網站連接埠，對方才能連進來；而你的伺服器回傳網頁給對方時，防火牆也會自動放行，不需要額外設定 Outbound。

你目前是在排查**無法連線**的問題，還是想**限制特定程式的網路權限**？告訴我你的具體需求，我可以幫你判斷該設定哪一種規則。

**可以，而且在現代防火牆中這是預設的運作模式。**（註：「全雙公」應為網路術語**「全雙工 Full-Duplex」**，指資料可以同時雙向傳送與接收。）
防火牆規則的設定雖然分成 Inbound（入站）與 Outbound（出站），但這是在控制**「連線發起（建立通道）的權限」**，一旦通道建立成功，資料傳輸本身就是**全雙工（雙向同時流通）**的。

為什麼只需設 Outbound 就能雙向溝通？
這歸功於現代防火牆的**狀態檢測（Stateful Inspection）**機制：

1. **發起連線（Outbound）：** 當你的電腦主動向外部伺服器發起連線（例如透過 TCP 協定），防火牆會檢查 Outbound Rules。若規則允許，這條連線就會建立，並在防火牆的「狀態表（State Table）」中記錄這筆連線。
2. **雙向傳輸（全雙工）：** 通道打通後，在這個連線（Session）的生命週期內，你的電腦可以傳送資料出去，對方伺服器也可以**同時回傳資料進來**（全雙工運作）。
3. **自動放行回程流量：** 對方回傳的資料封包抵達你的電腦時，防火牆比對狀態表發現「這是剛才允許出去的連線回應」，就會**直接放行**，完全不會被 Inbound Rules 阻擋。

什麼情況下「全雙工」會被打破？
如果你使用的是沒有狀態檢測功能的**無狀態防火牆（Stateless Firewall）**，例如部分雲端平台（如 AWS）的 **Network ACL（NACL）**：

- 它不會記憶連線狀態。
- 你除了要在 Outbound 允許資料出去，還必須在 Inbound 手動開放對應的回傳連接埠（通常是 Ephemeral Ports 1024-65535），否則資料出得去、回不來，就無法完成雙向通訊。

你目前是在設定**一般作業系統的防火牆**（如 Windows 防火牆），還是在設定**雲端平台的網路規則**（如 AWS Security Group 或 NACL）？告訴我你的使用環境，我可以幫你確認是否需要成對設定規則。