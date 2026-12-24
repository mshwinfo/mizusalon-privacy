# 謎之茶室 mizusalon 隱私權政策 / Privacy Policy

最後更新 / Last updated：2026-12-24

開發者 / Developer：mshwinfo（個人開發者）

聯絡信箱 / Contact：mizuhara@mshw.info


---

## 繁體中文

### 1. 本應用是什麼
謎之茶室 mizusalon（以下稱「本應用」）是為 HarmonyOS NEXT 開發的第三方 Telegram 客戶端。本應用非 Telegram 官方應用，與 Telegram 無隸屬關係，亦未獲其背書。本應用使用 Telegram 官方開放的 TDLib 函式庫與公開 API 與 Telegram 伺服器連線。

### 2. 我們收集什麼
**開發者不收集、不接收、不保存任何使用者資料。** 本應用沒有任何開發者自有的伺服器。

- **帳號與訊息**：您的手機號碼、驗證碼、密碼、聯絡人、對話與訊息內容，只在您的裝置與 Telegram 伺服器之間傳輸，依 Telegram 的隱私權政策（https://telegram.org/privacy）處理。開發者無法存取。
- **本地資料**：登入狀態、訊息快取、對話列表與下載的媒體檔案儲存在本應用的裝置沙箱目錄，受系統保護，解除安裝即全部刪除。
- **保留對方刪除的訊息**（設定 → 謎之茶室功能 → 聊天進階，預設關閉）：打開後，對方刪除的訊息會把原始內容另存在本應用的裝置沙箱（每個對話最多 300 則），重新進對話仍看得到並標示「對方已刪除（本機保留）」。只存在您這支手機、不會上傳；您可長按該訊息刪除，清空歷史記錄、刪除對話、登出或解除安裝時一併刪除。
- **通話紀錄檔**：通話時，通話元件會在本應用沙箱寫入一份連線除錯紀錄（只含連線狀態與網路資訊，不含聲音或影像內容），每通覆寫、不會自動傳送給任何人，解除安裝即刪除。
- **裝置資訊**：TDLib 連線時會向 Telegram 回報裝置型號與系統版本（作為 Telegram「已登入裝置」清單的顯示用途），這是 Telegram 協定的必要欄位，開發者不另行收集。
- **從其他 App 分享進來的內容**：您在其他 App 選擇分享給本應用的文字、照片、影片或檔案，會先複製到本應用沙箱，再只傳送到您選定的對話。
- **多帳號**：您最多可登入 5 個帳號，各自的資料分開存放在沙箱；App 開著時，其他帳號只用來接收新訊息通知。在設定中登出某個帳號，會請 Telegram 終止該帳號在本裝置的登入階段並刪除它在沙箱裡的資料。
- **秘密對話**：秘密對話的加密金鑰與訊息只存在您的裝置與對方的裝置，不會同步到您其他已登入的裝置，開發者與 Telegram 都無法讀取。
- **從其他 App 開啟的連結**：您在瀏覽器或其他 App 點選 t.me / tg: 連結並選擇用本應用開啟時，本應用只取得那一條連結，用來開啟對應的對話或功能。
- **從通訊錄尋找朋友**：只有在您於「聯絡人」分頁點選「從通訊錄尋找」時，本應用才會開啟 HarmonyOS 系統的聯絡人選擇畫面，並只取得您在畫面中勾選的聯絡人姓名與電話號碼。這些資料直接傳送到 Telegram 伺服器，用來找出哪些人有 Telegram 帳號，並把他們加入您的 Telegram 聯絡人，依 Telegram 的隱私權政策處理；不會傳送給開發者。本應用不會在背景讀取、上傳或同步您的通訊錄。第一次使用前會先顯示說明；匯入的聯絡人可在本應用的聯絡人資料頁刪除。
- **診斷紀錄**：本應用會把連線錯誤寫進系統的本機日誌（密碼、驗證碼、金鑰等欄位會先遮蔽），只留在您的裝置上，不會傳送給任何人。

### 3. 第三方服務
- **Telegram**：訊息服務提供者。
- **翻譯服務**：只有在您點選某則訊息的「翻譯」，或您自行在設定中開啟「自動翻譯」時，訊息文字才會送到您選擇的翻譯提供者（預設為「免費自動」：先用 Telegram 官方翻譯，失敗時改用 Google 翻譯；可改為只用其中一個）。自動翻譯預設關閉，只翻譯您正開著的對話中新收到的訊息。
- **AppGallery 更新檢查**：本應用會透過華為 AppGallery 的更新服務查詢是否有新版本（啟動後一天最多一次，可在設定中關閉），由華為依其隱私政策處理。
- **機器人小程式（Mini App）與付款頁**：只有在您點選機器人的按鈕、選單、小程式連結或選單入口（例如錢包等由 Telegram 提供的入口）時，本應用才會在內建瀏覽器開啟該機器人的網頁；第一次開啟某個小程式連結前會先請您確認。開啟時 Telegram 會把您的帳號識別碼、名稱、用戶名與語言等基本資料提供給該小程式；您在網頁中輸入或傳送的資料由該機器人 / 網站經營者依其政策處理，與開發者及 Telegram 無關。付款資料（如卡號）只輸入在付款服務商的網頁，本應用不保存。
- **系統掃碼（Scan Kit）**：掃描 QR Code 使用 HarmonyOS 系統掃碼畫面，本應用只取得掃描結果的文字；用於登入桌面 / 網頁版時，會在您確認後交由 Telegram 處理。
- 本應用**不含**廣告 SDK、分析 SDK 或任何追蹤元件。

### 4. 權限用途
| 權限 | 用途 |
|---|---|
| 網路（INTERNET） | 與 Telegram 伺服器連線收發訊息 |
| 網路狀態（GET_NETWORK_INFO） | 顯示連線中 / 離線狀態 |
| 通知 | 新訊息以系統通知提醒並顯示未讀角標；首次使用時由系統詢問，可隨時在系統設定關閉 |
| 麥克風（MICROPHONE） | 只在兩種情況使用：（1）您按下麥克風按鈕錄製語音訊息，錄音存在本應用沙箱，只傳送給您選擇的對話；（2）語音通話、多人通話或群組語音聊天室進行中：1 對 1 與多人通話的聲音經端對端加密後傳給通話對象（經由 Telegram 的中繼伺服器或點對點連線）；群組語音聊天室的聲音經 Telegram 伺服器轉送給聊天室的參與者。本應用不錄製也不保存通話內容。第一次使用時由系統詢問，可隨時在系統設定關閉 |
| 相機（CAMERA） | 只在兩種情況使用：（1）視訊通話、多人通話或群組語音聊天室中您開啟鏡頭時，畫面傳給通話對象或聊天室的參與者（傳輸方式同麥克風），本應用不錄影也不保存；（2）您錄製「圓形影片」訊息時，錄好的影片存在本應用沙箱，只傳送給您選擇的對話。第一次使用時由系統詢問，可隨時在系統設定關閉 |
| 位置（APPROXIMATELY_LOCATION、LOCATION） | 只在您於對話中選擇「傳送位置」或機器人要求您分享位置、且您確認後，取得一次目前位置並傳送到該對話；若您選擇「分享即時位置」，在您設定的期間內、本應用開著時每 30 秒更新一次位置給該對話，可隨時按「停止」。本應用不在背景定位、不保存位置紀錄。第一次使用時由系統詢問，可只允許概略位置，也可隨時在系統設定關閉 |

本應用不申請通訊錄或儲存讀取權限。「從通訊錄尋找」使用系統的聯絡人選擇畫面（Contacts Kit），本應用只取得您當下勾選的聯絡人。一般拍照與錄影透過系統相機（Camera Picker）進行，本應用只取得您拍下並確認的那一張照片或那一段影片；選取相簿照片透過系統圖片選擇器進行，只取得您當下選定的項目。

### 5. 兒童
本應用不以 13 歲以下兒童為對象。Telegram 服務條款要求使用者年滿 16 歲（部分地區 13 歲）。

### 6. 資料刪除
在本應用內「登出」會請 Telegram 伺服器終止本裝置的登入階段並清除本地快取；解除安裝本應用會刪除沙箱內全部資料。您的 Telegram 帳號資料由 Telegram 保管，刪除帳號請依 Telegram 官方流程。

### 7. 變更
本政策如有變更，會更新上方日期並於應用商店頁面公告。

<a id="android"></a>

### 8. Android 測試版
本應用另有 Android 測試版，由開發者在本倉庫的下載頁（https://mshwinfo.github.io/mizusalon-privacy/downloads/ ）以 APK 提供，不經 Google Play。Android 版同樣使用 TDLib 與 Telegram 伺服器連線，上方第 2、5、6 節同樣適用；與鴻蒙版不同的地方：
- **功能較少**：目前有登入、對話列表、文字聊天（含轉發、釘選、多選），照片、影片、檔案、語音、貼圖的顯示與傳送，以及個人 / 群組資料頁、Telegram 聯絡人、建立與管理群組和頻道、編輯自己的個人資料、搜尋與共享媒體、論壇主題、下載清單、設定（外觀、隱私與安全、通知、儲存與網路用量、對話資料夾、代理）、多帳號與本機密碼鎖，投票、骰子、位置、聯絡人卡與待辦清單，機器人按鈕、小程式（Mini App）與訊息翻譯，限時動態，以及 1 對 1 語音 / 視訊通話、多人通話與群組 / 頻道語音聊天室（只有 arm64 手機）；上方提到的即時位置分享、錄製語音訊息與圓形影片、手機通訊錄、自動翻譯、更新檢查等，Android 測試版都還沒有，也不會用到。
- **聯絡人**：聯絡人列表是您 Telegram 帳號裡的聯絡人，由 Telegram 提供；Android 測試版不讀取手機通訊錄。您手動「新增聯絡人」時輸入的名字與電話號碼只會傳送到 Telegram 伺服器，用來找出對方的帳號並加入您的 Telegram 聯絡人。
- **個人資料與群組管理**：您編輯的名字、用戶名、簡介，選來當頭像的照片（自己或群組 / 頻道的頭像），以及群組名稱、說明、成員權限、管理員權限與邀請連結，都只會傳送到 Telegram 伺服器，不會傳送給開發者。選頭像使用系統的檔案 / 圖片選擇畫面，只取得您選定的那一張。
- **搜尋**：您輸入的搜尋字詞由本機的 TDLib 送到 Telegram 伺服器查詢（對話、公開群組 / 頻道、訊息），不會傳送給開發者。「最近」找過的對話與「常用聯絡人」是 Telegram 帳號的功能，由 Telegram 保存並與您其他裝置同步；可在搜尋頁長按移除或按「清除」全部清掉。共享媒體分頁只是向 Telegram 查詢該對話的照片、檔案與連結，不另外保存。
- **論壇主題**：建立、重新命名、關閉、釘選、刪除主題，以及在主題裡發的訊息，都只會傳送到 Telegram 伺服器，不會傳送給開發者。
- **下載清單**：您在訊息上開啟、播放或另存的檔案會記在下載清單裡；清單由本機的 TDLib 存在應用程式私有目錄的資料庫中，不會上傳給 Telegram 或開發者。可在下載清單移除單一項目或清除已完成的項目，並選擇是否一併刪除檔案；解除安裝即全部刪除。
- **設定**：隱私設定（誰可以看到上線狀態、電話、頭像等）、已讀時間、封鎖名單、兩步驗證密碼、自動刪除帳號期間、私人 / 群組 / 頻道的通知設定，以及終止其他裝置的登入，都是 Telegram 帳號的設定，由本機的 TDLib 直接送到 Telegram 伺服器，不會傳送給開發者；兩步驗證密碼只用來向 Telegram 設定，本應用不保存。外觀（深淺色）只存在應用程式私有目錄的設定檔。網路用量統計由本機的 TDLib 計算並存在本機，可隨時重設；「清除快取」會刪除已下載的媒體檔案，不影響雲端資料。對話資料夾的名稱、圖示與條件是 Telegram 帳號的設定，只送到 Telegram 伺服器並與您其他裝置同步。
- **代理**：您加入的代理伺服器（位址、連接埠、帳號密碼或 MTProto 密鑰）只存在本機 TDLib 的資料庫，用來經由該代理連線到 Telegram；啟用後，您與 Telegram 之間的連線會經過該代理伺服器（由您選擇的代理經營者處理），本應用不會把代理設定傳送給開發者。
- **多帳號**：最多可登入 5 個帳號，每個帳號的資料分開存放在應用程式私有目錄的不同資料夾；帳號清單（各帳號的使用者 ID、名字與電話號碼，用來顯示切換選單）存在同一目錄的設定檔。同一時間只有目前使用中的帳號連線，所以只有它收得到通知。登出某個帳號會請 Telegram 終止該帳號在本裝置的登入，並刪除它在本機的資料。
- **本機密碼鎖**：您設定的密碼鎖與緊急密碼只以加鹽雜湊（PBKDF2）存在應用程式私有目錄的設定檔，不保存原文，也不傳送到任何地方。輸入緊急密碼會立即登出目前帳號並清除密碼鎖。
- **位置**：只有您在附件選單選「位置」→「傳送目前位置」時才定位一次：第一次會由系統詢問位置權限，之後用 Android 系統的定位服務（LocationManager，不經 Google Play 服務）取得座標，直接作為訊息送到該對話（Telegram 伺服器），不會在背景定位、不保存位置紀錄，也不會傳送給開發者。訊息裡的位置會顯示地圖縮圖：縮圖由本機的 TDLib 向 Telegram 伺服器索取（`getMapThumbnailFile`，會送出該位置的座標），不使用其他地圖服務。點位置卡時，會把座標交給您手機上的地圖 App（`geo:` 連結）開啟；手機沒有地圖 App 時改用瀏覽器開 OpenStreetMap 網頁（https://www.openstreetmap.org ），這時該座標會送到 OpenStreetMap，適用其隱私權政策。
- **投票、聯絡人卡與待辦清單**：您投的票、建立的投票 / 待辦清單，以及勾選的項目，都只送到 Telegram 伺服器。傳送聯絡人卡時，會把該聯絡人在您 Telegram 帳號裡的名字與電話號碼（如果 Telegram 有提供）送到對話中；按聯絡人卡的「加入聯絡人」會把卡片上的名字與電話送到 Telegram 伺服器加入您的 Telegram 聯絡人。骰子類表情的結果由 Telegram 伺服器決定。
- **機器人按鈕與小程式（Mini App）**：您按下機器人的按鈕或自訂鍵盤時，按鈕內容只送到 Telegram 伺服器再轉給該機器人；自訂鍵盤的「分享電話」會在您確認後把自己的聯絡人卡（名字與電話號碼）傳到該對話，「傳送位置」依上方「位置」所述定位一次，「選擇使用者 / 群組 / 頻道」只把您選的對象分享給該機器人。小程式依上方鴻蒙版「機器人小程式」所述處理：第一次開某個機器人的小程式前會先請您確認，用 Android 系統的 WebView 在 App 內開啟，網頁內容與您在網頁中輸入的資料由該機器人 / 網站經營者處理；網頁的 Cookie 與暫存由系統 WebView 存在應用程式私有目錄。網址 / 登入按鈕用您手機的瀏覽器開啟。小程式內付款目前不支援。
- **翻譯**：只有您長按訊息選「翻譯」，或在「設定 → 翻譯服務」按「用目前設定翻譯這句」時，才會把那段文字送到您選的翻譯提供者（預設「免費自動」：先用 Telegram 官方翻譯 `translateText`，失敗時改用 Google 翻譯的公開網頁端點 translate.googleapis.com，這時文字會送到 Google，適用其隱私權政策；可改成只用其中一個）。譯文只暫存在記憶體，關閉 App 即清除；提供者、目標語言與顯示方式存在應用程式私有目錄的設定檔。沒有自動翻譯。
- **限時動態**：限時動態只經 Telegram 伺服器收發。您點「新增動態」選的那一張照片或那一段影片，只有在按「發布」後才會上傳到 Telegram，並依您選的「誰可以看」（所有人 / 聯絡人 / 摯友 / 指定的人）、保留時間與「保留在個人頁」「禁止轉存」設定發布；發布前只在本機讀取影片長度，不會修改或另存檔案。觀看別人的限時動態時，Telegram 會把您記為觀看者（發布者看得到），❤ 反應也會讓發布者看到；回覆會以私訊傳給發布者並附上那則限時動態。查看自己限時動態的觀看者清單時，名單來自 Telegram 伺服器，只顯示在畫面上。限時動態的照片與影片和其他媒體一樣快取在應用程式私有目錄。
- **語音 / 視訊通話**：只有在您按下電話 / 視訊按鈕撥打，或接聽來電時才使用麥克風；只有在視訊通話或您在通話中按「開啟鏡頭」時才使用相機（使用 Android 的 Camera2，只在通話中開啟）。撥打、接聽、掛斷等信令由本機的 TDLib 送到 Telegram 伺服器；聲音與畫面經端對端加密後傳給通話對象（經由 Telegram 的中繼伺服器或點對點連線，點對點時對方可能看到您的 IP 位址，與官方 App 相同），不經過開發者，本應用不錄音、不錄影也不保存通話內容，Android 測試版也不寫通話紀錄檔。通話中會有一則「通話中」常駐通知（前景服務），讓 App 切到背景時麥克風 / 相機不被系統停掉；來電時用系統預設鈴聲與震動，並以來電通知（鎖屏時全螢幕顯示）提醒，通話結束後恢復。通話紀錄（誰在何時打來、通話長度）是 Telegram 帳號的訊息，由 Telegram 保存。
- **多人通話與語音聊天室**：只有在您按下「加入其他人」、「加入」、「開始語音聊天室」或接聽多人通話邀請時才使用麥克風（相機只在您按「開啟鏡頭」時）。加入、邀請、靜音、舉手、錄製等操作由本機的 TDLib 送到 Telegram 伺服器；多人通話（會議通話）的聲音與畫面在本機經 TDLib 端對端加密後，經 Telegram 伺服器轉送給參與者；群組 / 頻道語音聊天室的聲音與畫面經 Telegram 伺服器轉送給聊天室的參與者（與官方 App 相同，不是端對端加密）。不經過開發者，本應用不錄音也不保存通話內容；管理員按「開始錄製」時是由 Telegram 伺服器錄製，所有參與者都會看到「錄製中」，檔案存到開始錄製者的「已儲存的訊息」。您加入時的名稱與頭像（或您選的頻道 / 群組身分）會讓其他參與者看到。
- **分享螢幕**：只有在多人通話或語音聊天室中您按「分享螢幕」並在系統的擷取螢幕同意畫面按允許後，才擷取您的螢幕畫面（為此 Android 版多了 FOREGROUND_SERVICE_MEDIA_PROJECTION 權限，每次分享都要重新同意）。畫面不含聲音，傳送方式與上面的鏡頭畫面相同，本應用不錄影也不保存；分享期間系統的通知列會一直顯示擷取圖示，您可以隨時停止。編輯群組 / 頻道的「RTMP 串流」只顯示 Telegram 提供的網址與金鑰，讓您自己貼到直播軟體，本應用不會用它傳送任何資料。
- **權限**：只申請網路（INTERNET）、網路狀態（ACCESS_NETWORK_STATE）、通知（POST_NOTIFICATIONS）、前景服務（FOREGROUND_SERVICE、FOREGROUND_SERVICE_SPECIAL_USE，以及通話用的 FOREGROUND_SERVICE_MICROPHONE、FOREGROUND_SERVICE_CAMERA），通話用的麥克風（RECORD_AUDIO）、相機（CAMERA，撥打 / 接聽或開鏡頭時才由系統詢問，拒絕相機仍可語音通話）、音訊設定（MODIFY_AUDIO_SETTINGS，切換聽筒 / 擴音）、全螢幕來電通知（USE_FULL_SCREEN_INTENT）、震動（VIBRATE）與保持喚醒（WAKE_LOCK，聽筒模式貼耳時關螢幕），以及位置（ACCESS_COARSE_LOCATION、ACCESS_FINE_LOCATION，只在傳送目前位置時由系統詢問，拒絕也不影響其他功能；可隨時在系統設定撤銷）。通知權限用來顯示新訊息通知，Android 13 以上第一次使用時由系統詢問，可隨時在系統設定關閉。前景服務只在您於「設定 → 通知與音效」打開「背景保持連線」時才啟動（預設關閉），用途是讓 App 在背景時仍與 Telegram 保持連線以收到通知，期間通知列會常駐一則「保持連線中」；開啟時本應用會帶您到系統的電池最佳化設定，是否排除由您決定。
- **通知**：App 執行中時，通知內容（對話名稱、大頭貼、訊息預覽）由本機的 TDLib 產生、只顯示在您的手機上，不經過開發者或任何第三方推播服務。
- **自訂提示音**：您在「提示音」頁按「上傳音檔…」選的那一個音檔，只上傳到您的 Telegram 帳號（已儲存的通知音效，其他登入同一帳號的裝置也看得到）；選用後 App 把它下載並複製到本應用的資料夾，供通知播放。提示音的選擇（各類對話與單一對話）存在您的 Telegram 帳號。不經過開發者，也不送給其他第三方。Windows 測試版相同。
- **離線通知（Android 測試版，UnifiedPush，預設關閉）**：只有您在「設定 → 通知與音效」打開「離線通知（UnifiedPush）」才會使用。打開後：
  - App 在手機上產生一組加密金鑰（私鑰只存在本應用的資料夾，不會傳出），並把公鑰與一個推播網址登記給 Telegram。
  - App 被關掉時，Telegram 把**加密過的**通知（內含對話名稱、寄件者與訊息預覽）送到開發者的轉送伺服器（Cloudflare Workers），轉送伺服器原封不動轉給您手機上的 UnifiedPush 分發器所使用的伺服器（例如 ntfy.sh，由您自己選擇與安裝的第三方服務），最後在您的手機上解密顯示。
  - 轉送伺服器與分發器的伺服器**都沒有金鑰、看不到通知內容**；轉送伺服器不使用資料庫、不保存通知，紀錄只有分發器伺服器的主機名稱、回應狀態與資料大小。它們能看到的是傳送的時間、資料大小與連線的 IP 位址。分發器伺服器的資料處理依該服務的隱私權政策。
  - 推播網址裡帶有您的分發器網址，以伺服器金鑰加密，Telegram 與其他人無法從網址讀出。
  - 關掉開關後，App 會取消目前帳號在 Telegram 的登記並通知分發器移除；其他帳號在下次切換過去時取消。
- **傳送照片與檔案**：使用 Android 系統的照片挑選器與檔案選擇器，只有您選取的項目會交給本應用，不需要也不申請讀取相簿或儲存空間的權限。選取的檔案會先複製到應用程式的暫存目錄（cache）再上傳到 Telegram，系統可隨時清除這些暫存檔。從其他 App「分享」到本應用時也一樣：只讀取您分享的那幾個檔案與文字，複製到暫存目錄後，傳送給您在「分享到…」選擇的對話；不送出就直接丟棄。
- **下載與開啟**：收到的照片、影片、檔案下載後存在應用程式私有目錄，影片與 GIF 在 App 內播放。您選擇「用其他程式開啟」時，只把該檔案的暫時讀取權限交給您選的程式（Android FileProvider）。
- **存到相簿 / 另存到手機**：只有您在選單按下時才會存。Android 10 以上直接寫進手機共用的「Pictures/mizusalon」「Movies/mizusalon」「Music/mizusalon」或「Download/mizusalon」資料夾，不需要也不申請儲存權限；Android 8–9 由系統的存檔畫面讓您選位置。存出去的檔案不再受本應用管理，解除安裝也不會刪除。
- **本地資料**：存在 Android 的應用程式私有目錄，並關閉 Android 的雲端備份（allowBackup=false），所以不會被備份到 Google 帳號；解除安裝即全部刪除。
- **第三方服務**：除 Telegram 外只會在您主動使用時連線到下列服務：上面「位置」所述、手機沒有地圖 App 時由您點開的 OpenStreetMap 網頁；「翻譯」所述的 Google 翻譯；您開啟的機器人小程式網頁。不含廣告、分析或追蹤 SDK。
- 之後 Android 版加上新功能時，會依上方鴻蒙版對應的說明處理資料，並更新本節。

<a id="windows"></a>

### 9. Windows 測試版
本應用另有 Windows 測試版（免安裝 zip），同樣由開發者在本倉庫的下載頁提供，不經 Microsoft Store。Windows 版與 Android 版共用同一套程式，同樣使用 TDLib 與 Telegram 伺服器連線，上方第 2、5、6 節同樣適用；與鴻蒙版不同的地方：
- **功能較少**：與 Android 測試版相同，目前有登入、對話列表、文字聊天、照片 / 影片 / 檔案 / 語音 / 貼圖、資料頁、Telegram 聯絡人、建立與管理群組 / 頻道、編輯個人資料、搜尋與共享媒體、論壇主題、下載清單、設定、多帳號與本機密碼鎖，投票、骰子、位置與聯絡人卡、待辦清單的顯示（投票、待辦清單、聯絡人卡、骰子也能傳送），機器人按鈕、訊息翻譯與限時動態（處理方式同 Android 測試版）；不能語音 / 視訊通話（有人打來時只顯示來電畫面，請改用手機接聽，可在電腦上拒接，拒接只送到 Telegram 伺服器）；不使用相機、麥克風，也不取得電腦的位置（電腦版不能傳送目前位置），也不讀取電腦上的通訊錄（聯絡人、個人資料、群組管理、搜尋、論壇主題、下載清單與設定的處理方式同 Android 測試版；下載清單存在 `%APPDATA%\mizusalon` 的資料庫中，外觀、帳號清單與密碼鎖雜湊存在同一資料夾的 `app-settings.properties`，各帳號的資料在 `td`、`td_1` 等子資料夾）。
- **通知**：App 開著時，新訊息會以 Windows 通知（系統匣氣泡）顯示，未讀數顯示在視窗標題與工作列；內容由本機的 TDLib 產生，只顯示在您的電腦上，不經過開發者或任何第三方服務。關掉 App 後不會收到通知。
- **傳送與開啟檔案**：傳送時用 Windows 的檔案對話框，只讀取您選取的檔案並上傳到 Telegram，不另外複製。收到的檔案下載到下方的資料夾；影片、GIF 與圓形影片在 App 內播放（0.21.0 起，用 Windows 內建的解碼元件在本機播放，不經過開發者或第三方），您按「開啟」、播放語音或選「用預設程式開啟」時，會交給 Windows 為該檔案類型設定的預設程式。「另存新檔…」只會把檔案複製到您在存檔對話框選的位置。
- **本地資料**：存在 `%APPDATA%\mizusalon`（TDLib 資料庫與下載的檔案）。如果您自行輸入 api_id / api_hash，會存在同一資料夾的 `credentials.properties`。刪除該資料夾即清除全部本機資料。
- **執行環境**：zip 內附 Eclipse Temurin（OpenJDK）精簡版 Java 執行環境，只在本機執行，不會連線到 Oracle、Eclipse 或其他第三方。
- **位置**：訊息裡的位置顯示 Telegram 伺服器產生的地圖縮圖（同 Android 測試版）；點位置卡會用預設瀏覽器開 OpenStreetMap 網頁（https://www.openstreetmap.org ），這時該座標會送到 OpenStreetMap，適用其隱私權政策。
- **機器人小程式（Mini App）**：Windows 版沒有內嵌瀏覽器，小程式會在您確認後用預設瀏覽器開啟；這時網址（含 Telegram 提供給該小程式的帳號基本資料）交給瀏覽器，網頁內容由該機器人 / 網站經營者處理，主按鈕與回傳資料給機器人等功能無法使用。
- **限時動態**：處理方式同 Android 測試版；影片限時動態 0.21.0 起下載後在 App 內播放。
- **第三方服務**：除 Telegram 外只會在您主動使用時連線到下列服務：點位置卡時開啟的 OpenStreetMap 網頁、翻譯時的 Google 翻譯（同 Android 測試版）、您開啟的機器人小程式網頁。不含廣告、分析或追蹤 SDK。
- 之後 Windows 版加上新功能時，會依上方鴻蒙版對應的說明處理資料，並更新本節。

---

## English

### 1. What this app is
mizusalon ("the App") is a third-party Telegram client for HarmonyOS NEXT. It is not an official Telegram app and is not affiliated with or endorsed by Telegram. The App connects to Telegram servers using Telegram's official open-source TDLib library and public API.

### 2. What we collect
**The developer does not collect, receive or store any user data.** The App has no developer-operated servers.

- **Account and messages**: your phone number, verification codes, password, contacts, chats and message contents travel only between your device and Telegram's servers and are governed by Telegram's Privacy Policy (https://telegram.org/privacy). The developer has no access to them.
- **Local data**: sign-in state, message cache, chat list and downloaded media are stored in the App's protected sandbox on your device and are deleted when the App is uninstalled.
- **Keep messages deleted by others** (Settings → mizusalon features → Advanced chat, off by default): when on, a message someone else deletes is saved with its original content in the App's sandbox on your device (up to 300 per chat), so it stays visible, marked "Deleted by sender (kept on this device)", after you reopen the chat. It stays on your phone only and is never uploaded; you can delete it with a long press, and it is removed when you clear the chat history, delete the chat, sign out or uninstall the App.
- **Call log file**: during a call, the calling component writes a connection debug log to the App sandbox (connection state and network information only, no audio or video). It is overwritten on each call, never sent anywhere automatically, and deleted when the App is uninstalled.
- **Device information**: when connecting, TDLib reports the device model and OS version to Telegram so the session appears in your Telegram "Active Sessions" list. This is a required field of the Telegram protocol; the developer does not collect it separately.
- **Content shared from other apps**: text, photos, videos or files you choose to share to the App from other apps are copied into the App sandbox and sent only to the chats you pick.
- **Multiple accounts**: you can sign in to up to 5 accounts. Each account's data is stored separately in the sandbox; while the App is open, other accounts are used only to receive new-message notifications. Logging an account out in Settings asks Telegram to terminate that account's session on this device and deletes its data from the sandbox.
- **Secret chats**: encryption keys and messages of secret chats exist only on your device and the other party's device. They are not synced to your other signed-in devices, and neither the developer nor Telegram can read them.
- **Links opened from other apps**: when you tap a t.me / tg: link in a browser or another app and choose to open it with the App, the App receives only that link and uses it to open the matching chat or feature.
- **Finding friends from your contacts**: only when you tap "Find from phone contacts" in the Contacts tab, the App opens the HarmonyOS system contact picker and receives only the names and phone numbers of the contacts you select there. They are sent directly to Telegram's servers so Telegram can find which of them have Telegram accounts, and they are added to your Telegram contacts, governed by Telegram's Privacy Policy. They are never sent to the developer. The App never reads, uploads or syncs your address book in the background. An explanation is shown before the first use; imported contacts can be deleted from their profile page in the App.
- **Diagnostic logs**: the App writes connection errors to the system's on-device log (passwords, codes, keys and similar fields are masked first). These logs stay on your device and are never sent anywhere.

### 3. Third-party services
- **Telegram**: the messaging service provider.
- **Translation**: message text is sent to the translation provider you selected (by default "Free auto": Telegram's own translation first, falling back to Google Translate; you can pick just one of them instead) only when you tap "Translate" on a message, or when you turn on "Auto-translate" in Settings yourself. Auto-translate is off by default and only covers new incoming messages in the chat you have open.
- **AppGallery update check**: the App asks Huawei AppGallery's update service whether a newer version exists (at most once a day after launch; can be turned off in Settings). Huawei processes this under its own privacy policy.
- **Bot Mini Apps and payment pages**: only when you tap a bot's button, menu, Mini App link or a menu entry provided by Telegram (such as a wallet), the App opens that bot's web page in an in-app browser. You are asked to confirm before a Mini App link is opened for the first time. When it opens, Telegram provides that Mini App with basic account data such as your account identifier, name, username and language. Anything you enter or send there is handled by that bot or website operator under its own policy, not by the developer or Telegram. Payment details (such as card numbers) are entered only on the payment provider's page and are not stored by the App.
- **System QR scanner (Scan Kit)**: QR scanning uses the HarmonyOS system scanner, and the App only receives the decoded text. When used to sign in to Telegram Desktop or Web, it is passed to Telegram only after you confirm.
- The App contains **no** advertising SDK, analytics SDK or tracking component.

### 4. Permissions
| Permission | Purpose |
|---|---|
| Internet (INTERNET) | Connect to Telegram servers |
| Network state (GET_NETWORK_INFO) | Show connecting / offline status |
| Notifications | Deliver new-message notifications and an unread badge; requested by the system on first use and can be turned off in system settings at any time |
| Microphone (MICROPHONE) | Used only in two cases: (1) while you record a voice message after tapping the microphone button — the recording stays in the App sandbox and is sent only to the chat you choose; (2) during a voice call, group call or group voice chat — audio of one-to-one and group calls is end-to-end encrypted and sent to the other participants (through Telegram relay servers or a peer-to-peer connection); audio of a group voice chat is relayed by Telegram's servers to its participants. The App does not record or store call audio. Requested by the system on first use and can be turned off in system settings at any time |
| Camera (CAMERA) | Used only in two cases: (1) during a video call, group call or group voice chat while your camera is on — video is sent to the other participants in the same way as audio, and the App does not record or store it; (2) while you record a round video message — the recording stays in the App sandbox and is sent only to the chat you choose. Requested by the system on first use and can be turned off in system settings at any time |
| Location (APPROXIMATELY_LOCATION, LOCATION) | Used only when you choose "Send location" in a chat, or a bot asks you to share your location, and you confirm: the App gets your current position once and sends it to that chat. If you choose "Share live location", the App updates your position in that chat every 30 seconds while it is open, for the period you chose; you can tap "Stop" at any time. No background location and no location history. Requested by the system on first use; you may allow approximate location only, and can turn it off in system settings at any time |

The App does not request contacts or storage read permissions. "Find from phone contacts" uses the system contact picker (Contacts Kit), and the App only receives the contacts you select at that moment. Taking regular photos and videos uses the system camera (Camera Picker), and the App only receives the photo or video you take and confirm. Choosing from your gallery uses the system picker and exposes only the items you select.

### 5. Children
The App is not directed at children under 13. Telegram's Terms of Service require users to be at least 16 (13 in some regions).

### 6. Data deletion
"Log out" inside the App asks Telegram to terminate this device's session and clears the local cache. Uninstalling the App removes all sandbox data. Your Telegram account data is held by Telegram; to delete your account, follow Telegram's official procedure.

### 7. Changes
If this policy changes, the date above will be updated and a notice posted on the store listing.

### 8. Android test build
The App also has an Android test build, offered by the developer as an APK on this repository's download page (https://mshwinfo.github.io/mizusalon-privacy/downloads/ ), not through Google Play. It also connects to Telegram's servers through TDLib, and sections 2, 5 and 6 above apply to it as well. Differences from the HarmonyOS version:
- **Fewer features**: currently sign-in, the chat list, text chats (including forward, pin and multi-select), viewing and sending photos, videos, files, voice messages and stickers, profile pages for people, groups and channels, your Telegram contacts, creating and managing groups and channels, editing your own profile, search and shared media, forum topics, a downloads list, settings (appearance, privacy and security, notifications, storage and network usage, chat folders, proxy), multiple accounts, a local passcode lock, polls, dice, locations, contact cards and checklists, bot buttons, Mini Apps and message translation, stories, one-to-one voice / video calls, and group calls and group / channel voice chats (arm64 phones only). Live location sharing, recording voice messages and round videos, the phone's address book, auto-translate and update checks described above are not in the Android test build and are not used.
- **Contacts**: the contact list is the contacts in your Telegram account, provided by Telegram; the Android test build does not read your phone's address book. When you use "Add contact", the name and phone number you type are sent only to Telegram's servers to find that person's account and add them to your Telegram contacts.
- **Profile and group management**: the name, username and bio you edit, the photo you choose as a profile picture (yours or a group's / channel's), and group names, descriptions, member permissions, admin rights and invite links are sent only to Telegram's servers, never to the developer. Choosing a picture uses the system file / photo picker, and the App receives only the one picture you select.
- **Search**: the words you search for are sent by TDLib on your device to Telegram's servers to look up chats, public groups / channels and messages; they are not sent to the developer. "Recent" chats and "Top contacts" are features of your Telegram account, kept by Telegram and synced with your other devices; you can remove them by long-pressing on the search page or clear them all with "Clear". The shared media tabs only ask Telegram for that chat's photos, files and links and keep no separate copy.
- **Forum topics**: creating, renaming, closing, pinning and deleting topics, and the messages you post in topics, are sent only to Telegram's servers, not to the developer.
- **Downloads list**: files you open, play or save from messages are recorded in the downloads list. The list is kept by TDLib on your device in a database in the App's private storage and is not uploaded to Telegram or the developer. You can remove single items or clear completed ones in the downloads list, and choose whether to delete the files too; uninstalling removes all of it.
- **Settings**: privacy settings (who can see your online status, phone number, profile photo and so on), read times, the blocked list, the two-step verification password, the account self-destruct period, notification settings for private chats / groups / channels, and terminating other devices' sessions are settings of your Telegram account. TDLib on your device sends them straight to Telegram's servers; they are not sent to the developer, and the two-step verification password is used only to set it with Telegram and is not kept by the App. Appearance (light / dark) is stored only in a settings file in the App's private storage. Network usage statistics are counted and kept on your device by TDLib and can be reset at any time; "Clear cache" deletes downloaded media files and does not affect anything in the cloud. Chat folder names, icons and rules are settings of your Telegram account, sent only to Telegram's servers and synced with your other devices.
- **Proxy**: proxy servers you add (address, port, username and password or MTProto secret) are stored only in TDLib's database on your device and used to connect to Telegram through that proxy. While a proxy is enabled, your connection to Telegram passes through that proxy server (run by the proxy operator you chose); the App does not send proxy settings to the developer.
- **Multiple accounts**: you can sign in to up to 5 accounts; each account's data is kept in a separate folder in the App's private storage. The account list (each account's user ID, name and phone number, used for the switcher) is stored in a settings file in the same storage. Only the account currently in use is connected, so only it receives notifications. Logging out of an account asks Telegram to end that account's session on this device and deletes its local data.
- **Local passcode lock**: the passcode and panic passcode you set are stored only as salted hashes (PBKDF2) in a settings file in the App's private storage; the passcodes themselves are not kept and are never sent anywhere. Entering the panic passcode logs out the current account immediately and removes the passcode lock.
- **Location**: your location is read only when you choose Location → "Send current location" in the attachment menu, and only once: the system asks for location permission the first time, then the App gets the coordinates from Android's own location service (LocationManager, not Google Play services) and sends them as a message to that chat (Telegram's servers). There is no background location, no location history is kept, and nothing is sent to the developer. Locations in messages show a map preview that TDLib on your device requests from Telegram's servers (`getMapThumbnailFile`, which sends the coordinates of that location); no other map service is used. Tapping a location card hands the coordinates to a map app on your phone (`geo:` link); if there is none, OpenStreetMap (https://www.openstreetmap.org ) opens in your browser, which sends those coordinates to OpenStreetMap under its privacy policy.
- **Polls, contact cards and checklists**: your votes, the polls and checklists you create and the items you tick are sent only to Telegram's servers. Sharing a contact sends that contact's name and phone number from your Telegram account (if Telegram provides it) to the chat; "Add to contacts" on a contact card sends the card's name and phone number to Telegram's servers to add them to your Telegram contacts. Dice results are decided by Telegram's servers.
- **Bot buttons and Mini Apps**: when you press a bot's button or custom-keyboard key, the button data goes only to Telegram's servers, which pass it to that bot. The custom keyboard's "Share phone" sends your own contact card (name and phone number) to that chat after you confirm, "Send location" reads your location once as described under Location, and "Choose users / group / channel" shares only the ones you pick with that bot. Mini Apps are handled as described for the HarmonyOS "Bot Mini Apps" above: you are asked to confirm before a bot's Mini App opens for the first time, it opens inside the App in Android's system WebView, and the page and anything you enter there are handled by that bot or website operator; the page's cookies and cache are kept by the system WebView in the App's private storage. URL and login buttons open in your phone's browser. Payments inside Mini Apps are not supported yet.
- **Translation**: text is sent to the translation provider you selected only when you long-press a message and choose "Translation", or tap "Translate this sentence with current settings" in Settings → Translation (default "Free auto": Telegram's own translation `translateText` first, falling back to Google Translate's public web endpoint translate.googleapis.com, in which case the text goes to Google under its privacy policy; you can pick just one of them). Translations are cached in memory only and cleared when the App closes; the provider, target language and display mode are stored in a settings file in the App's private storage. There is no auto-translate.
- **Stories**: stories are sent and received only through Telegram's servers. The photo or video you pick under "Add story" is uploaded to Telegram only when you tap "Publish", and is posted with the audience you chose (everyone / contacts / close friends / selected people), the duration, and the "Keep on profile" and "Protect content" settings; before posting, the App only reads the video's length on your device and does not change or copy the file. When you view someone's story, Telegram records you as a viewer (the poster can see this), and a ❤ reaction is visible to the poster; a reply is sent to the poster as a private message that quotes the story. The viewer list of your own stories comes from Telegram's servers and is only shown on screen. Story photos and videos are cached in the App's private storage like other media.
- **Voice / video calls**: the microphone is used only when you place a call with the phone / video button or answer an incoming call; the camera only in a video call or when you tap "Camera on" during a call (Android Camera2, opened only during the call). Call signalling (placing, answering, ending) is sent by the local TDLib to Telegram's servers; audio and video are end-to-end encrypted and sent to the other person (through Telegram relay servers or a peer-to-peer connection — with peer-to-peer the other person may see your IP address, as in the official app), never through the developer. The App does not record or store call audio or video, and the Android test build writes no call log file. During a call a persistent "Ongoing call" notification (foreground service) keeps the microphone / camera running while the App is in the background; incoming calls use the system default ringtone and vibration plus an incoming-call notification (full screen on the lock screen), which are cleared when the call ends. Call history (who called when, and for how long) is part of your Telegram messages, kept by Telegram.
- **Group calls and voice chats**: the microphone is used only when you tap "Add others", "Join", "Start voice chat" or answer a group call invitation (the camera only when you tap "Camera on"). Joining, inviting, muting, raising your hand and recording are sent by TDLib on your device to Telegram's servers. In group (conference) calls, audio and video are end-to-end encrypted on your device by TDLib and relayed to the participants through Telegram's servers; in group / channel voice chats, audio and video are relayed to the participants through Telegram's servers (same as the official apps, not end-to-end encrypted). Nothing passes through the developer, and the App does not record or keep call content. When an admin taps "Start recording", the recording is made by Telegram's servers, every participant sees "Recording", and the file goes to the Saved Messages of the person who started it. Other participants can see the name and picture you join with (or the channel / group identity you choose).
- **Screen sharing**: your screen is captured only when you tap "Share screen" in a group call or voice chat and allow the system's screen capture prompt (this is why the Android build adds the FOREGROUND_SERVICE_MEDIA_PROJECTION permission; you are asked again every time). No audio is captured; the picture is sent the same way as camera video above, and the App does not record or keep it. While sharing, the system shows a capture icon in the status bar and you can stop at any time. "RTMP stream" in the group / channel editor only shows the URL and key that Telegram provides so you can paste them into your own streaming software; the App never sends any data with them.
- **Permissions**: only Internet (INTERNET), network state (ACCESS_NETWORK_STATE), notifications (POST_NOTIFICATIONS), foreground service (FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE, plus FOREGROUND_SERVICE_MICROPHONE and FOREGROUND_SERVICE_CAMERA for calls), for calls the microphone (RECORD_AUDIO) and camera (CAMERA — asked by the system only when you place / answer a call or turn the camera on; declining the camera still allows voice calls), audio settings (MODIFY_AUDIO_SETTINGS, to switch between earpiece and speaker), full-screen incoming-call notifications (USE_FULL_SCREEN_INTENT), vibration (VIBRATE) and wake lock (WAKE_LOCK, to turn the screen off when held to your ear), and location (ACCESS_COARSE_LOCATION, ACCESS_FINE_LOCATION — asked by the system only when you send your current location; declining does not affect anything else, and you can revoke it in system settings at any time). The notification permission is used to show new-message notifications; on Android 13 and later the system asks on first use, and you can turn it off in system settings at any time. The foreground service runs only if you turn on "Stay connected in background" in Settings → Notifications and Sounds (off by default), so the App keeps its Telegram connection while in the background to receive notifications; while it runs, a persistent "Staying connected" notification is shown. When you turn it on, the App takes you to the system battery-optimization settings; whether to exempt the App is up to you.
- **Notifications**: while the App is running, notification content (chat name, avatar, message preview) is produced by TDLib on your device and shown only on your phone; it does not pass through the developer or any third-party push service.
- **Custom notification sounds**: the one audio file you choose with "Upload sound…" on the Sound page is uploaded only to your Telegram account (saved notification sounds, also visible on your other devices signed in to the account); once chosen, the App downloads it and copies it into the App's own folder to play it with notifications. Your sound choices (per chat type and per chat) are stored in your Telegram account. Nothing goes to the developer or other third parties. The same applies to the Windows test build.
- **Offline notifications (Android test build, UnifiedPush, off by default)**: used only if you turn on "Offline notifications (UnifiedPush)" in Settings → Notifications and Sounds. When it is on:
  - The App creates an encryption key pair on your phone (the private key stays in the App's own folder and is never sent anywhere) and registers the public key and a push address with Telegram.
  - While the App is closed, Telegram sends **encrypted** notifications (which contain the chat name, sender and message preview) to the developer's relay server (Cloudflare Workers). The relay forwards them unchanged to the server used by the UnifiedPush distributor on your phone (for example ntfy.sh, a third-party service you choose and install yourself), and they are decrypted and shown on your phone.
  - Neither the relay nor the distributor's server has the key or can read the notifications. The relay uses no database and keeps no notifications; its logs contain only the distributor server's host name, the response status and the data size. What these servers can see is when data is sent, its size and the connecting IP addresses. The distributor's server handles data under that service's own privacy policy.
  - The push address contains your distributor address encrypted with a server key, so neither Telegram nor anyone else can read it from the address.
  - When you turn it off, the App removes the current account's registration with Telegram and tells the distributor to remove it; other accounts are removed the next time you switch to them.
- **Sending photos and files**: the App uses Android's system photo picker and file picker, so only the items you select are handed to the App; it does not need or request permission to read your gallery or storage. Selected files are first copied to the App's cache folder and then uploaded to Telegram; the system may clear these cached copies at any time. The same applies when you "Share" to the App from another app: only the files and text you share are read, copied to the cache folder, and sent to the chats you pick in "Share to…"; if you do not send them, they are discarded.
- **Downloading and opening**: received photos, videos and files are downloaded into app-private storage, and videos and GIFs play inside the App. When you choose to open one in another app, only temporary read access to that file is granted to the app you pick (Android FileProvider).
- **Save to gallery / Save to phone**: files are saved only when you choose it from the menu. On Android 10 and later they are written to the shared "Pictures/mizusalon", "Movies/mizusalon", "Music/mizusalon" or "Download/mizusalon" folder without requesting any storage permission; on Android 8–9 the system save screen lets you pick the location. Saved copies are no longer managed by the App and are not removed when you uninstall it.
- **Local data**: stored in Android's app-private storage with Android cloud backup turned off (allowBackup=false), so it is not backed up to your Google account; uninstalling removes all of it.
- **Third-party services**: besides Telegram, only these, and only when you use them: the OpenStreetMap web page you open from a location card when your phone has no map app (see Location), Google Translate (see Translation), and the bot Mini App pages you open. No ads, analytics or tracking SDKs.
- When features are added to the Android version, data will be handled as described for the corresponding HarmonyOS features above, and this section will be updated.

### 9. Windows test build
The App also has a Windows test build (portable zip), offered by the developer on this repository's download page, not through the Microsoft Store. It shares its code with the Android version, also connects to Telegram's servers through TDLib, and sections 2, 5 and 6 above apply to it as well. Differences from the HarmonyOS version:
- **Fewer features**: the same as the Android test build — sign-in, the chat list, text chats, photos / videos / files / voice messages / stickers, profile pages, your Telegram contacts, creating and managing groups / channels, editing your profile, search and shared media, forum topics, a downloads list, settings, multiple accounts, a local passcode lock, showing polls, dice, locations, contact cards and checklists (polls, checklists, contact cards and dice can also be sent), bot buttons, message translation and stories (handled as in the Android test build). It cannot make or answer voice / video calls (an incoming call only shows a call screen asking you to answer on your phone; you can decline it, which is sent only to Telegram's servers), and it does not use the camera or microphone, does not get your computer's location (the desktop app cannot send its current location), and does not read any address book on your computer (contacts, profile edits, group management, search, forum topics, the downloads list and settings are handled as in the Android test build; the downloads list is kept in a database in `%APPDATA%\mizusalon`, and the appearance setting, account list and passcode hashes in `app-settings.properties` in the same folder, with each account's data in subfolders such as `td` and `td_1`).
- **Notifications**: while the App is running, new messages are shown as Windows notifications (tray balloons), and the unread count appears in the window title and taskbar. The content is produced by TDLib on your computer and shown only there; it does not pass through the developer or any third-party service. No notifications arrive once the App is closed.
- **Sending and opening files**: when sending, the App uses the Windows file dialog and reads only the files you select to upload them to Telegram, without making extra copies. Received files are downloaded into the folder below; from 0.21.0 videos, GIFs and round video messages play inside the App using Windows' built-in decoders on your computer (nothing goes to the developer or third parties); when you open a file, play a voice message or choose "Open in default player", it is handed to the default Windows app for that file type. "Save as…" only copies the file to the location you choose in the save dialog.
- **Local data**: stored in `%APPDATA%\mizusalon` (the TDLib database and downloaded files). If you enter your own api_id / api_hash, they are saved in `credentials.properties` in the same folder. Deleting that folder removes all local data.
- **Runtime**: the zip includes a trimmed Eclipse Temurin (OpenJDK) Java runtime that runs locally only and does not connect to Oracle, Eclipse or any other third party.
- **Location**: locations in messages show a map preview generated by Telegram's servers (as in the Android test build); clicking a location card opens OpenStreetMap (https://www.openstreetmap.org ) in your default browser, which sends those coordinates to OpenStreetMap under its privacy policy.
- **Bot Mini Apps**: the Windows build has no built-in browser, so after you confirm, a Mini App opens in your default browser. Its address (including the basic account data Telegram provides to that Mini App) is handed to the browser, the page is handled by that bot or website operator, and the main button and sending data back to the bot do not work.
- **Stories**: handled as in the Android test build; from 0.21.0 video stories are downloaded and played inside the App.
- **Third-party services**: besides Telegram, only these, and only when you use them: the OpenStreetMap web page you open from a location card, Google Translate when you translate (as in the Android test build), and the bot Mini App pages you open. No ads, analytics or tracking SDKs.
- When features are added to the Windows version, data will be handled as described for the corresponding HarmonyOS features above, and this section will be updated.
