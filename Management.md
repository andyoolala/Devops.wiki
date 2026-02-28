## DB / SYS OPS Command Risk Level

### SQL 指令風險分類

| 風險等級 | 指令                        | 資料庫       | 用途說明   | 風險原因       | 需變更單 | 需senior覆核 |
| ---- | ------------------------- | --------- | ------ | ---------- | ---- | ----- |
| 🔴 高 | `DROP DATABASE`           | ALL | 刪除資料庫  | 不可逆        | 是    | 是     |
| 🔴 高 | `DROP TABLE`              | ALL | 刪除資料表  | 資料遺失       | 是    | 是     |
| 🔴 高 | `TRUNCATE TABLE`          | MSSQL     | 清空資料   | 無法Rollback | 是    | 是     |
| 🔴 高 | `DELETE` 無WHERE           | ALL | 刪除資料   | 大量資料遺失     | 是    | 是     |
| 🔴 高 | `ALTER TABLE DROP COLUMN` | ALL | 移除欄位   | 結構破壞       | 是    | 是     |
| 🔴 高 | `RESTORE DATABASE`        | ALL | 還原資料庫  | 覆蓋現有資料     | 是    | 是     |
| 🔴 高 | `db2stop force`           | DB2       | 強制停止DB | 中斷交易       | 是    | 是     |
| 🔴 高 | `IMPORT`                  | ALL       | 匯入資料   | 覆蓋現有資料       | 是    | 是    |
| 🟡 中 | `CREATE INDEX`            | ALL | 建立索引   | 效能影響       | 是    | 建議    |
| 🟡 中 | `ALTER INDEX REBUILD`     | MSSQL     | 重建索引   | IO壓力       | 是    | 建議    |
| 🟡 中 | `ALTER TABLE ADD COLUMN WITH DEFUALT`   | Oracle       | 加欄位定義預設值   | 鎖表風險       | 是    | 建議    |
| 🟡 中 | `CREATE TABLE`            | ALL       | 建立資料表   |  錯誤設定重建風險       | 是    | 建議    |
| 🟡 中 | `REVOKE`                  | ALL       | 撤銷權限   | 權限失效       | 是    | 建議    |
| 🟡 中 | `UPDATE` `INSERT`         | ALL       | 變更資料   | 變更資料       | 是    | 建議    |
| 🟡 中 | `RUNSTATS`                | DB2       | 更新統計   | 查詢計畫改變     | 是    | 建議    |
| 🟡 中 | `REORG TABLE`             | DB2       | 重整資料   | 鎖表風險       | 是    | 建議    |
| 🟡 中 | `EXPORT`                  | ALL       | 匯出資料   | 效能影響       | 是    | 建議    |
| 🟢 低 | `SELECT`                  | ALL  | 查詢資料   | 不變更資料      | 否    | 否     |
| 🟢 低 | `GRANT`                   | ALL  | 授予權限   | 增加權限      | 否    | 否     |
| 🟢 低 | `ALTER TABLE ADD COLUMN WITH DEFUALT`   | DB2      | 加欄位定義預設值   | 無鎖表風險       | 是    | 建議    |
| 🟢 低 | `GET DB CFG`              | DB2       | 查看設定   | 查詢         | 否    | 否     |
| 🟢 低 | `sp_who2`                 | MSSQL     | 查看連線   | 查詢         | 否    | 否     |

### Linux / AIX 常用指令風險分類

| 風險等級 | 指令                      | 平台        | 用途說明           | 風險原因    |  需senior覆核 |
| ---- | ----------------------- | --------- | -------------- | ------- | ---- | 
| 🔴 高 | `rm -rf`                | Linux/AIX | 刪除檔案或目錄        | 不可逆刪除   |  是     |
| 🔴 高 | `mkfs`                  | Linux     | 建立檔案系統         | 清除磁碟資料  |  是     |
| 🔴 高 | `fdisk` / `parted`      | Linux     | 磁碟分割           | 破壞分割區風險 | 是     |
| 🔴 高 | `rmfs`                  | AIX       | 移除檔案系統         | 直接刪除FS  |  是     |
| 🔴 高 | `reducevg` / `exportvg` | AIX       | 移除Volume Group | 資料遺失風險  | 是     |
| 🔴 高 | `lvremove` / `vgremove` | Linux     | 刪除LVM          | 不可逆     |  是     |
| 🔴 高 | `shutdown` / `reboot`   | Linux/AIX | 重啟或關機          | 服務中斷    |  是     |
| 🔴 高 | 修改 `/etc/*`         | Linux     | 設定系統組態         | 重要組態修改  |  是     |
| 🔴 高 | `systemctl stop`        | Linux     | 停止核心服務         | 服務中斷    |  是     |
| 🟡 中 | `mount` / `umount`      | Linux/AIX | 掛載或卸載檔案系統      | 影響應用    | 建議    |
| 🟡 中 | `systemctl restart`     | Linux     | 重啟服務           | 短暫中斷    |  建議    |
| 🟡 中 | `lvcreate` / `vgcreate`  / `pvcreate` | Linux     | 建立LVM          |   錯誤設定重建風險     |  是     |
| 🟡 中 | `lvextend` / `pvextend` | Linux     | 延伸LVM          |  錯誤設定重建風險     |  是     |
| 🟡 中 | `chfs`                  | AIX       | 調整檔案系統大小     | 設定錯誤風險  | 建議    |
| 🟡 中 | `crontab -e`            | Linux/AIX | 修改排程           | 影響批次作業  |  建議    |
| 🟡 中 | `kill -9`               | Linux/AIX | 強制終止程序        | 資料不一致風險 |  建議    |
| 🟢 低 | `systemctl status`      | Linux     | 查看服務           | 查詢用途    |  建議    |
| 🟢 低 | `cat` / `head` / `more` | Linux     | 查看檔案內容       | 查詢用途    |  建議    |
| 🟢 低 | `ls`                    | Linux/AIX | 查看目錄           | 查詢用途    |  否     |
| 🟢 低 | `df -h`                 | Linux/AIX | 檢查容量           | 查詢用途    |  否     |
| 🟢 低 | `ps -ef`                | Linux/AIX | 查看程序           | 查詢      |  否     |
| 🟢 低 | `lsvg`                  | AIX       | 查看VG           | 查詢      |  否     |
| 🟢 低 | `errpt`                 | AIX       | 查看錯誤日誌         | 查詢      |  否     |

### Linux / AIX 檔案複製/搬移風險分類

```
`cp`  / `move`  / `scp` / `rsync`  {source}    {target} 
```

| 風險等級 | 動作                           | 說明 |
| ---- | --------------------------------- | --------- |
| 🔴 高 | 以 root 或sudo 執行              | 特權行為   |
| 🔴 高 | 任何指令 + target = 重要目錄      | 可能覆蓋既有重要檔案         |
| 🟡 中 |  `move` + source = 空目錄 / 單一檔案 | 原始檔案變更         |
| 🟡 中 | `cp -r` / `rsync -avp` + target = 既有目錄        | 覆蓋既有檔案        |
| 🟢 低 | `cp` + target = 檔案 / 空目錄      | 備份         |

重要目錄 (`/etc`, `/bin`, `/usr`) 

### Windows Server 作業風險分類

| 風險等級 | 用途         | 相關指令                                    | 風險說明   | 需變更單 | 需雙人覆核 |
| ---- | ---------- | --------------------------------------- | ------ | ---- | ----- |
| 🔴 高 | 磁碟格式化      | `Format-Volume`                         | 資料完全刪除 | 是    | 是     |
| 🔴 高 | 強制刪除目錄     | `Remove-Item -Recurse -Force`           | 不可逆    | 是    | 是     |
| 🔴 高 | 停止關鍵服務     | `Stop-Service MSSQLSERVER`              | 服務中斷   | 是    | 是     |
| 🔴 高 | 移除AD/DC    | `Uninstall-ADDSDomainController`        | 影響整個網域 | 是    | 是     |
| 🔴 高 | 關閉防火牆      | `Set-NetFirewallProfile -Enabled False` | 安全風險   | 是    | 是     |
| 🟡 中 | 重新啟動服務     | `Restart-Service`                       | 短暫中斷   | 是    | 建議    |
| 🟡 中 | 建立使用者      | `New-LocalUser`                         | 權限管理   | 是    | 建議    |
| 🟢 低 | 查看服務       | `Get-Service`                           | 查詢     | 否    | 否     |
| 🟢 低 | 查看程序       | `Get-Process`                           | 查詢     | 否    | 否     |
| 🟢 低 | `ipconfig` | 查詢IP資訊                                  | 查詢     | 否    | 否     |


高風險作業必須：

已確認完整備份

已確認可還原

有明確 Rollback 計畫

避開尖峰時段

不得於 Production 直接測試語法
