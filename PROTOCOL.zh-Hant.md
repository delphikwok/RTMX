# RTMX — Real Time Message Exchange (v1.0)｜繁體中文版

> 本文件為 [`PROTOCOL.md`](PROTOCOL.md) 的繁體中文譯本。英文版為規範來源；如中英文版本
> 有任何歧義，一律以英文版 `PROTOCOL.md` 為準。實作指引請見 `IMPLEMENTATION.md`。
>
> 本文件僅定義線格式（wire format）、封包語義與協議行為。
>
> RTMX 專為低延遲、非阻塞的 UDP 傳輸而設計：**無隊頭阻塞（Head-of-Line blocking）**、
> **無 ACK／重傳停頓**、**寬限期水位淘汰（grace-period watermark eviction）**，以及
> **非阻塞的丟棄診斷事件**。
>
> 關鍵詞 **MUST**（必須）、**MUST NOT**（不得）、**SHOULD**（應該）、**SHOULD NOT**
> （不應該）、**MAY**（可以）依 RFC 2119 的定義解讀。

---

## 1. 架構與路由規則

### 1.1 傳輸與中繼模型

- **傳輸**：純 UDP。預設監聽埠為 **`47892`**。實作必須（MUST）允許覆寫監聽埠。
- **無狀態中繼（Stateless Relay）**：伺服器對每個資料包（datagram）執行驗證、工作階段
  查詢、標頭改寫與扇出轉送。伺服器不得（MUST NOT）進行跨封包的 `Message` 重組，也不得
  （MUST NOT）緩存重傳。
- 路由僅限於 §1.3 所列的三種語義；協議不包含其他路由規則引擎。

### 1.2 身分與多重連線

- `SenderId` 與 `ReceiverId` 為 UTF-8 字串，以 `/` 作為階層式群組分隔符，深度不限
  （例如 `TeamA/User1`、`Floor1/Room2/Node3`）。
- 一個 ID 是由非空 `/` 分隔片段所組成的序列，長度至多為 `RTMX_MAX_ID_BYTES` 位元組
  （不含結尾的 `0x0D`）。
  - `SenderId` 必須（MUST）非空。
  - `ReceiverId` 可以（MAY）為空（全域廣播），或可以（MAY）以單一結尾 `/` 結束
    （群組前綴廣播）。兩個 ID 都禁止前導 `/` 與空片段（包括 `//`）。
- 位元組值 `0x0D`、`0x0A` 與子字串 `//` 不得（MUST NOT）出現在 ID 內部。
- 同一個 `SenderId` 可以（MAY）同時擁有**多個作用中的 `ConnectionId` 實例**。
- `SenderConnectionId`（16 位元，大端序）由伺服器在認證時指派；認證前為 `0x0000`。
- `ReceiverConnectionId`（16 位元，大端序）由傳送端初始化為 `0x0000`；中繼時由伺服器
  依每個目標連線改寫。

### 1.3 路由語義

1. **全域廣播（Global Broadcast）**：空的 `ReceiverId`（線上的表示法為緊接一個 `0x0D`
   結束符）。扇出至所有作用中的連線。可以（MAY）配置是否排除回送給傳送端自身
   （略過傳送端自己的連線）。
2. **群組前綴廣播（Group Prefix Broadcast）**：以 `/` 結尾（例如 `TeamA/`、`TeamA/Sub/`）。
   扇出至所有其綁定 ID 符合該精確前綴的作用中連線。
3. **精確／多連線扇出（Exact / Multi-Connection Fan-out）**：非空且不以 `/` 結尾的 ID
   （例如 `TeamA/User1`）。扇出至每一個綁定該精確 ID 的作用中 `ConnectionId`，並使用
   各連線最新的端點 `(ip, port)`。

### 1.4 去重與部分送達

- 伺服器必須（MUST）對每個中繼資料包解析出的目標 `ReceiverConnectionId` 去重，使任一
  連線絕不會收到同一資料包的重複副本。
- UDP 允許部分送達。不得（MUST NOT）因為某一個目標連線掉落資料包而使 `Message` 失敗
  或停頓。

### 1.5 工作階段綁定與標頭改寫

- 登入時，伺服器將 `SenderConnectionId` 綁定至一個已認證的 `SenderId`。
- 對每個中繼資料包，伺服器必須（MUST）驗證其中的 `SenderConnectionId` 與來源端點已
  認證工作階段一致；不符的聲明必須（MUST）被拒絕，或被覆寫為已綁定的工作階段值。
- 轉送前，伺服器必須（MUST）將 `ReceiverConnectionId` 改寫為目標連線被指派的 ID
  （每一份扇出副本各自獨立改寫）。
- 伺服器必須（MUST）拒絕或丟棄非來自已認證來源的 `TYPE_PACKET` 資料包。

---

## 2. 線格式（嚴格大端序／網路位元組序）

所有多位元組整數欄位皆以網路位元組序（大端序）編碼。
線上沒有獨立的 `ChunkLength` 欄位：`ChunkPayload` 是 UDP 資料包中標頭欄位之後的剩餘
位元組。

| 順序 | 欄位 | 寬度／編碼 | 說明 |
| :--- | :--- | :--- | :--- |
| 1 | `Magic` | 8 位元 | 固定 `0xA5`（二進位 `10100101`）；僅用於快速過濾，非安全邊界 |
| 2 | `Version` | 8 位元 | 協議版本（RTMX v1.0 為 `0x01`） |
| 3 | `Flags` | 8 位元 | 位元遮罩（見 §3.2） |
| 4 | `Type` | 8 位元 | 封包類型列舉（見 §3.3） |
| 5 | `SenderConnectionId` | 16 位元，大端序 | 由伺服器指派；認證前為 `0x0000` |
| 6 | `ReceiverConnectionId` | 16 位元，大端序 | 用戶端送 `0x0000`；伺服器依中繼目標改寫 |
| 7 | `SenderId` | UTF-8 + `0x0D` | 以 CR 結束；有效性規則見 §1.2 |
| 8 | `ReceiverId` | UTF-8 + `0x0D` | 單獨的 `0x0D` = 全域廣播；結尾 `/` = 群組前綴 |
| 9 | `MessageId` | 64 位元，大端序 | 同一 `Message` 的所有分片共用；見 §5.1 |
| 10 | `MessageLength` | 64 位元，大端序 | 完整 `Message` 的總位元組長度 |
| 11 | `SequenceNumber` | 64 位元，大端序 | 該分片在 `Message` 中的 0 起始序號 |
| 12 | `ChunkPayload` | 變長 | 資料包中兩個 `0x0D` 結束符與 24 位元組尾段之後的剩餘位元組 |

### 2.1 資料包驗證

違反以下任一規則的資料包即為畸形，必須（MUST）在不產生副作用的情況下被拒絕或丟棄：

- `Magic` 不是 `0xA5`，或資料包長度不足以包含 8 位元組的固定前綴。
- `Version` 不是 `0x01`。
- `SenderId` 或 `ReceiverId` 缺少 `0x0D` 結束符。
- 任一 ID 超過 `RTMX_MAX_ID_BYTES`、不是合法 UTF-8、包含 `0x0A` 或 `//`，或違反
  §1.2 的 ID 形式。
- 第二個 `0x0D` 結束符之後剩餘不足 24 位元組，無法容納 `MessageId`、`MessageLength`
  與 `SequenceNumber`。
- `MessageLength` 超過 `RTMX_MAX_MESSAGE_LENGTH`。
- 對 `TYPE_PACKET` 而言：`MessageLength` 為 `0`、`ChunkPayload` 為空，或
  `len(ChunkPayload) > MessageLength`。對控制封包而言，零長度 payload 可以（MAY）視為
  合法。
- `Type` 不是 §3.3 定義的封包類型；接收端必須（MUST）丟棄無法辨識的類型。
- 保留的 flag 位元（第 5–7 位）在傳送時必須（MUST）為 `0`，接收時必須（MUST）被忽略
  以保持向前相容。
- 接收端合理性檢查：若中繼資料包的 `ReceiverConnectionId` 非零且不等於接收端自身被
  指派的連線 ID，接收端必須（MUST）將其丟棄。

---

## 3. 常數與控制封包規則

### 3.1 網路與標頭常數

| 常數 | 值 | 意義 |
| :--- | :--- | :--- |
| `RTMX_DEFAULT_UDP_PORT` | `47892` | 預設 UDP 監聽埠（可覆寫） |
| `RTMX_MAGIC` | `0xA5` | 固定 8 位元 magic |
| `RTMX_VERSION_1` | `0x01` | RTMX v1.0 協議版本 |
| `RTMX_MAX_ID_BYTES` | `255` | `SenderId`／`ReceiverId` 最大位元組長度（不含 `0x0D` 結束符） |
| `RTMX_MAX_MESSAGE_LENGTH` | `16777216`（16 MiB） | `MessageLength` 的硬性上限（位元組） |
| `RTMX_MAX_CREDENTIAL_BYTES` | `512` | `TYPE_AUTH` 中 `CredentialLen` 的最大值 |

### 3.2 Flags（8 位元遮罩）

| Flag | 值 | 說明 |
| :--- | :--- | :--- |
| `FLAG_NONE` | `0x00` | 無旗標 |
| `FLAG_FRAGMENT` | `0x01` | 位元 0：訊息被分割為多個分片 |
| `FLAG_LAST_CHUNK` | `0x02` | 位元 1：分片訊息的最後一個分片 |
| `FLAG_CONTROL` | `0x04` | 位元 2：控制封包 |
| `FLAG_COMPRESSED` | `0x08` | 位元 3：payload 已壓縮 |
| `FLAG_HIGH_PRIO` | `0x10` | 位元 4：優先／低延遲提示 |
| 位元 5–7 | — | 保留：傳送時為 `0`，接收時忽略 |

### 3.3 Type（8 位元列舉）

| 類型 | 值 | 說明 |
| :--- | :--- | :--- |
| `TYPE_AUTH` | `0x01` | 用戶端 -> 伺服器：認證請求 |
| `TYPE_AUTH_OK` | `0x02` | 伺服器 -> 用戶端：認證成功 |
| `TYPE_AUTH_FAIL` | `0x03` | 伺服器 -> 用戶端：認證失敗 |
| `TYPE_PACKET` | `0x10` | 資料訊息（可能是一個分片） |
| `TYPE_PING` | `0x20` | 保持連線／存活探測 |
| `TYPE_PONG` | `0x21` | 保持連線回應 |
| `TYPE_ACK` | `0x30` | 選用／保留 |
| `TYPE_ERROR` | `0x7F` | 錯誤通知 |

### 3.4 控制封包慣例

- 控制封包必須（MUST）在 `Flags` 中設定 `FLAG_CONTROL`。
- 除非該控制封包類型明確另有定義關聯方式，否則控制封包中的 `MessageId`、
  `MessageLength` 與 `SequenceNumber` 必須（MUST）為 `0`。
- 伺服器必須（MUST）拒絕或丟棄來自未認證來源（收到 `TYPE_AUTH_OK` 之前）的
  `TYPE_PACKET`。

---

## 4. 登入／認證封包規格

所有認證封包沿用標準標頭，並設定 `FLAG_CONTROL`、`ReceiverId = 0x0D`（空），以及
`MessageId = MessageLength = SequenceNumber = 0`。

### 4.1 `TYPE_AUTH`（用戶端 -> 伺服器）

- `SenderConnectionId`：`0x0000`
- `ReceiverConnectionId`：`0x0000`
- `SenderId`：登入身分路徑（UTF-8 + `0x0D`，須符合 §1.2）
- `ChunkPayload`：
  - `AuthMode`（8 位元）：`0x00` 開發／匿名，`0x01` token／工作階段金鑰，
    `0x02` 憑證雜湊。正式環境應（SHOULD）停用 `0x00`。
  - `NonceOrTimestamp`（64 位元，大端序）：選用的重放防護
  - `CredentialLen`（16 位元，大端序）：`CredentialBytes` 的位元組長度；不得
    （MUST NOT）超過 `RTMX_MAX_CREDENTIAL_BYTES`（`512`）
  - `CredentialBytes`（`CredentialLen` 位元組）：UTF-8 token 或摘要

### 4.2 `TYPE_AUTH_OK`（伺服器 -> 用戶端）

- `SenderConnectionId`：新指派的 16 位元連線 ID。多重連線登入時，同一 `SenderId`
  既有的連線不得（MUST NOT）被逐出。
- `ReceiverConnectionId`：`0x0000`
- `SenderId`：伺服器正規化後的身分路徑（UTF-8 + `0x0D`）
- `ChunkPayload`（選用）：`LeaseTtlSec`（32 位元，大端序），其後可接選用的
  重連／公告資料。無 payload 為合法；非空但不足 4 位元組的 payload 為畸形。

### 4.3 `TYPE_AUTH_FAIL`（伺服器 -> 用戶端）

- `SenderConnectionId`：`0x0000`
- `ReceiverConnectionId`：`0x0000`
- `SenderId`：回顯的 ID 或空（`0x0D`）
- `ChunkPayload`：
  - `ErrorCode`（16 位元，大端序）：

    | ErrorCode | 意義 |
    | :--- | :--- |
    | `0x0001` | 憑證無效 |
    | `0x0002` | ID／群組被拒絕 |
    | `0x0003` | ID 格式錯誤 |
    | `0x0004` | 已達連線數上限 |

  - `Reason`（UTF-8 剩餘位元組，選用）

### 4.4 認證可靠性

- 由於 UDP 可能掉包，用戶端必須（MUST）重試 `TYPE_AUTH`，直到收到 `TYPE_AUTH_OK`
  或 `TYPE_AUTH_FAIL`，或達到本地嘗試次數上限。
- 對於來自同一 `(ip, port)` 且憑證相符的重複 `TYPE_AUTH`，伺服器必須（MUST）回應冪等
  的 `TYPE_AUTH_OK`，而不是配置新的連線 ID。

---

## 5. 分片與傳輸語義

### 5.1 訊息識別與分片

- `MessageId` 是 64 位元無號值，由同一個 `Message` 的所有分片共用，且在一個工作階段
  內對每個 `SenderConnectionId` 嚴格遞增。`MessageId = 0` 是合法值，不得（MUST NOT）
  被視為「未設定」。
- 傳送端可以（MAY）為每則訊息選擇分片 payload 大小 `C`。在同一個分片 `Message` 內，
  `C` 為常數，且等於每個非最後分片的 payload 長度。
- `SequenceNumber` 是分片的 0 起始索引：`0, 1, ..., totalChunks - 1`。
  分片在完整 `Message` 中的位元組偏移為 `SequenceNumber * C`。
- `totalChunks = ceil(MessageLength / C)`。每個非最後分片恰好攜帶 `C` 位元組；最後一個
  分片攜帶 `MessageLength - (totalChunks - 1) * C` 位元組，其值落在 `1..=C`。依序號
  串接所有分片必須（MUST）恰好還原出 `MessageLength` 位元組。
- **未分片訊息**：`FLAG_FRAGMENT` 與 `FLAG_LAST_CHUNK` 皆未設定，
  `SequenceNumber = 0`，且 `len(ChunkPayload) = MessageLength`。
- **分片訊息**：每個分片都設定 `FLAG_FRAGMENT`；最後一個分片另外設定
  `FLAG_LAST_CHUNK`，且其 `SequenceNumber = totalChunks - 1`。單一分片的分片訊息
  （兩個旗標皆設定、`SequenceNumber = 0`、payload 長度 = `MessageLength`）為合法。
- 同一 `Message` 的每個分片必須（MUST）使用相同的 `MessageLength` 與一致的 `C`；
  分片的 payload 長度、序號或偏移若與這些規則衝突，即屬越界（`InvalidBounds`，
  見 §6.4）。

### 5.2 低延遲傳輸模型

- 傳送端必須（MUST）選擇 `C`，使產生的 UDP 資料包（標頭 + 兩個 `0x0D` 結束符 +
  payload）能容納於路徑 MTU／設定的資料包大小上限之內。
- 傳輸為射後不理：沒有 ACK、沒有重傳、沒有重傳停頓；傳送端不得（MUST NOT）阻塞等待
  網路回饋或 MTU 探測。
- 用戶端可以（MAY）週期性傳送 `TYPE_PING` 保持連線封包，以維持 NAT 的 UDP 映射。
- 傳送端將 `ReceiverConnectionId` 初始化為 `0x0000`；伺服器依每個目標改寫（§1.5）。

---

## 6. 接收端重組、寬限期淘汰與診斷

### 6.1 分區與水位

- 重組狀態必須（MUST）依 `SenderConnectionId` 分區。
- 重連／重新認證時，該 `SenderConnectionId` 的狀態必須（MUST）被重置，避免過期水位在
  連線 ID 重用時外洩。
- 每個 `SenderConnectionId` 追蹤 `completedWatermark`：該連線已完成訊息中最高的
  `MessageId`。在任何訊息完成之前，水位不存在（並非隱含為 `0`）；第一次完成時才設定。

### 6.2 待重組訊息緩衝

- 每個連線有一組以待重組訊息的 `MessageId` 為鍵的作用中緩衝。緩衝記錄目前為止收到的
  分片；一旦被較新的已完成訊息取代，可以（MAY）帶有一個寬限期截止時間。
- 收到 `MessageId` 的分片時：
  1. 若該 `MessageId` 已有緩衝（包括位於寬限期內的緩衝）：在邊界與去重驗證通過後接受
     該分片。重複分片予以忽略；分片大小／長度衝突屬於 `InvalidBounds`。
  2. 否則，若水位存在且 `MessageId <= completedWatermark`：立即丟棄該分片，並歸類為
     `StaleWatermark`。
  3. 否則：為 `MessageId` 開啟新的待重組緩衝，不因任何較舊的未完成緩衝而阻塞。
- 必須（MUST）支援亂序與交錯的訊息：同一 `Message` 內分片的到達順序任意，且同一連線
  的訊息可以（MAY）不依 `MessageId` 順序完成。

### 6.3 完成與淘汰規則

- **訊息完成時**（所有分片齊全，且恰好還原出 `MessageLength` 位元組）：
  1. 將完整的 `Message` 交付應用程式，並附上其 `senderId`、`senderConnectionId`、
     `messageId` 與 `fullPayload`。
  2. 推進 `completedWatermark = max(completedWatermark, messageId)`。
  3. 對每一個 `MessageId < completedWatermark` 的待重組緩衝：
     - 若寬限期大於零，將其標記為已被取代，寬限期截止時間為目前時間加上寬限期；
       已設定的截止時間予以保留（不延長）。
     - 若寬限期為零，立即以 `Superseded` 淘汰。
- **寬限期屆滿**：當目前時間到達已取代緩衝的寬限期截止時間時，以 `Superseded` 淘汰該
  緩衝。
- **閒置 TTL**：未完成緩衝的閒置時間（自最後一次接受分片起算）達到設定的閒置 TTL 時，
  必須（MUST）以 `TtlExpired` 淘汰。
- **硬性上限**：每連線待重組緩衝數量上限與緩衝位元組的全域記憶體上限，必須（MUST）以
  淘汰緩衝（原因為 `MemoryCap`）的方式強制執行。這些上限與閒置 TTL 優先於寬限期。
- 訊息仍可在其寬限期內完成；較晚完成的較舊訊息會被交付，且不會使
  `completedWatermark` 倒退（水位維持較高的值）。
- 緩衝被淘汰時，必須（MUST）移除該緩衝並產生對應原因的 `MessageDropped` 診斷。

### 6.4 丟棄原因

| 原因 | 意義 |
| :--- | :--- |
| `StaleWatermark` | 收到 `MessageId <= completedWatermark` 的分片，且沒有作用中／寬限期內的緩衝 |
| `Superseded` | 較新的 `MessageId` 完成且寬限期屆滿（或寬限期為零）後，待重組緩衝被淘汰 |
| `TtlExpired` | 未完成緩衝超過閒置 TTL |
| `MemoryCap` | 因每連線待重組緩衝上限或全域記憶體上限而提前淘汰緩衝 |
| `InvalidBounds` | `SequenceNumber`、`MessageLength`、分片大小或分片偏移畸形 |
| `SessionReset` | 因重連／重新認證而清除緩衝 |

### 6.5 診斷（`MessageDropped`）

- 接收端必須（MUST）提供 `MessageDropped` 診斷，至少攜帶：
  `senderId`、`senderConnectionId`、`messageId`、`reason`，並可選帶
  `receivedChunks`、`totalChunks` 與 `ageMs`。
- 診斷的派送必須（MUST）為**非阻塞**，且不得（MUST NOT）修改 `completedWatermark`
  或以其他方式改變重組狀態。
- `StaleWatermark` 診斷必須（MUST）依連線進行限流或抽樣，以避免大量丟包時產生事件
  風暴。`Superseded`、`TtlExpired`、`MemoryCap`、`InvalidBounds` 與 `SessionReset`
  必須（MUST）在每次緩衝淘汰時發出。
- 診斷緩衝必須（MUST）有界；溢出時可以（MAY）丟棄診斷，而不是阻塞接收路徑。

### 6.6 應用程式回呼契約

- RTMX 沒有內建的協議 `return` 值。應用層回呼傳遞完整狀態快照，並以單調遞增的
  `stateVersion` 保護。
- 應用程式消費端必須（MUST）強制執行單調的 `stateVersion` 檢查，使較晚完成的較舊訊息
  不會使 UI 或應用程式狀態倒退。
