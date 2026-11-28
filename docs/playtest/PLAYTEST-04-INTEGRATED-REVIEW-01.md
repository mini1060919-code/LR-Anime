# PLAYTEST-04-INTEGRATED-REVIEW-01｜整合驗收與接續

G1 **NO-GO**。Owner Windows 整合判定 **PENDING**。人工存讀檔依 Owner 決定延後，自動安全覆蓋持續保留。

## 版本鏈與保留證據

| 階段 | 本機 SHA | 結果與限制 |
|---|---|---|
| BALANCE-09 | `20dc460c0e02387779a8c1321fea0240a346e982` | 32/32 E2E。Owner 確認 Windows 啟動與初資充足感。長期生存判定按各案例留證。 |
| UX-01 | `c85a01335b3cb828cdeb747a7ffae0d19bc48bbb` | 教學避讓及選單。歷史完整回歸 30 PASS、5 FAIL，保留原 trace。 |
| UX-02 | `8ef1b1f5a82fac4258614dc7e4fa2cb6cf8b798c` | 完整展開、精簡分類工具列、完全關閉。歷史完整回歸 30 PASS、5 FAIL。 |
| BUILDING-VISIBILITY-04 | `e819f755fee609378e319f585b2e44a7236c3bd5` | 22 個原創程序化模型、29 棟固定場景對照，730/730 單元、2/2 針對性 E2E。歷史完整回歸 30 PASS、5 FAIL。 |
| 測試補驗基準 | `77bac6964c2ad2f0e09c95393c6c54b46960e510` | localStorage 使用實際預覽 origin。保留早期失敗與後續各項補驗。 |
| CHARACTER | `f7021f5c3a643c43a20266df602d7b20b59efcc7` | 38/38 E2E。具名派工、兩種自動管理、實際產量與缺工資訊。 |
| ADVISOR 文字實作 | `2d2192639f4d72366786f2906150be6c8f4c715e` | 澪文字引導，不占人口、床位或勞動名額。 |
| ADVISOR 最終 | `b0cdb6ae9bca7152340358a21ba827f296f8d781` | 41/41 E2E。BGM 候選的直接父提交。 |
| BGM 整合 | `7bd80892123c9fa932829739d2637bac3d23d8de` | 735/735 單元、建置成功、3/3 針對性 E2E。 |

角色到 BGM 的直接祖先順序為 CHARACTER → ADVISOR 文字實作 → ADVISOR 最終 → BGM 整合，已以 Git 查核。可驗證的 Git bundle 包含從既有 `cfa103c659aeb68aa97b448746ac944bbb16fd0d` 到 BGM 的累積提交。原始 `UX-BUILDING-VISIBILITY-02` 標記 **ORIGINAL_PATCH_UNAVAILABLE**，僅存歷史 SHA-256 `d1867d93d2d71a7e305cc6845d9a9adac53fe2294001a60b75a3bed0796345ba`。新視覺改善以 UX-02 為 Before 基準。

## 44 項完整回歸

沿用同 SHA 的原程序。該程序依音訊、存檔及 Smoke、介面、角色、教學、Seed 42／3／5 分組。此版文件記錄已核對的中途結果，完整結案須讀回 `full/terminal.txt` 和每組 `.last-run.json`。保留 `--trace=retain-on-failure`。首輪針對性 E2E 等待自然夜襲逾時，修正測試場景時間後 3/3，早期 trace 保留。以原始 log 區分測試時間、環境問題與遊戲缺陷。

## 音樂與授權

試聽 **OWNER_ACCEPTED**，全長整合的 Owner 判定 **PENDING**。五首程序化原創，無外部錄音或取樣，無人聲。WAV 母檔、OGG 與 MP3、Python／NumPy 生成碼、授權及逐檔校驗在私人資產包。前四首循環，黎明單次。使用 Python PSF、NumPy BSD-3-Clause、FFmpeg LGPL/GPL（依建置）、libvorbis BSD-style 與 LAME LGPL 工具。

| 曲目 | BPM／調性 | 長度 | 情境 |
|---|---|---:|---|
| BGM-01 最後的據點 | 68／D 小調 | 169.41 秒 | 主選單 |
| BGM-02 重建之光 | 85／F 大調 | 180.71 秒 | 白天 |
| BGM-03 無聲長夜 | 60／E 小調 | 192.00 秒 | 夜間 |
| BGM-04 最後防線 | 125／D 小調 | 122.88 秒 | 夜襲 |
| BGM-05 黎明之約 | 75／D 大調 | 76.80 秒 | 黎明 |

## Owner 驗收表

用 55,065,720 bytes 的 Windows 包，解壓後雙擊 `Start-LR-Anime.bat`，使用乾淨無痕工作階段。候選名與 SHA 先核對。停用新版服務用 `Stop-LR-Anime.bat`。回復點為原 ADVISOR Windows 包。

| 檢查 | Owner 判定 |
|---|---|
| 初資容錯、正常生產和擴建、熱浪後回補 | PENDING |
| 建築辨識、三態選單、教學避讓 | PENDING |
| 建造、選取、取消、拆除 | PENDING |
| 具名派工、解除、自動補位、真實角色貢獻 | PENDING |
| 澪首次出場、繁中與英文、收合、略過與重開 | PENDING |
| 五首 BGM、音量、靜音、情境切換與重啟 | PENDING |
| 人工存讀檔 | DEFERRED |

回報裝置、瀏覽器、候選 SHA、Seed、步驟、預期與實際現象，以及截圖。阻擋基本開始／施工／生存／資料安全列 P0 或依影響調整，主要體驗問題列 P1，非阻擋改善列 P2。Owner 確認依實際回報記錄。

## 角色素材權利

D-ART 64/64 VISUAL_PASSED、0/64 APPROVED。澪 `pset.chr_asagiri_mio.standard.v001` 仍為 draft，個別成品與校驗待補，`rights.chr_asagiri_mio.v001` 待補。四名現有原型凜、悠真、紗月、蓮與八名新增倖存者皆須按角色 ID、檔案校驗值、來源、授權或同意證據、允許用途、可再散布範圍和 Owner 正式批准分筆查核。立石怜灰紫母版是視覺決策。正式素材放行留待獨立核對。試玩使用候選原有合法呈現及文字備援。

## 治理

PR #10、#12、#25、#26 讀回均為 Open Draft、未合併。PLAYTEST-04 文件分支以 #26 Head 為基準，僅追加文件。原正式里程碑順序保留。G1 Owner 決策準備須待完整回歸和人工驗收證據，合併另行決定。

## 文件分支讀回與中途證據

44 項整合 E2E 的原程序仍執行中。本次推送快照讀到 **25 PASS**，音訊組 3/3、存檔與 Smoke 組 4/4、介面組 16/16 已終局。其餘分組終局依原 log。Unit 中保留 v4/v5/v6 與未知版本拒寫。Linux 等效啟動器已核驗 Windows 包解壓位元組、HTTP 及停止。Owner Windows 人工判定仍 PENDING。

私人備份把可驗證工作區檔案與版本總清冊交付至先前確認的私人資料夾。完整測試終局 ZIP 待原程序結案。角色權利查核見 [個別缺項](PLAYTEST-04-ART-RIGHTS-GAPS.md)。
