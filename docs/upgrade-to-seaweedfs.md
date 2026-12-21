# 圖片改存 SeaweedFS

> **正式機已完成切換（2026-12-21 13:39–13:41）。** 3,353 張圖片全部搬完，停機約 2 分鐘。
> 之後會用到的是「回退」和「之後」（備份、還原）；切換前的備份是主機上的 `backup/*-pre-seaweedfs-20261221-0539*`。

圖片檔案從主機的 `./images` 搬到 SeaweedFS（`seaweedfs` 服務，資料在 `dst_seaweed_data` volume），
backend 用 boto3 走 S3 API 存取，bucket 是 `dst`。
資料庫不用 migration，`image` 表不會被修改；搬移程式也不會改動或刪除 `./images` 裡的檔案。

搬移程式是 dst-backend 的 `scripts/images_seaweedfs.py`，以 `image` 表為準，可以中斷後重跑，
最後會把每個檔案讀回來和本機逐 byte 比對。有問題時離開碼是 1，最後一行印「失敗」。

以下指令都在主機的 `/home/user/dst` 執行，需要 Docker Compose 2.30 以上（`post_start`；正式機是 5.7.1）。2026-12-21 已在本機用同一份 compose 完整演練過
（搬移、中途強制中斷、切換、回退、再次切換、整個 volume 毀損後從備份還原）。

## 事前準備（不用停機）

1. 確認磁碟與記憶體夠用：`du -sh images; df -h .; free -h`。
   磁碟至少要有 `images` 的兩倍（備份 + SeaweedFS），記憶體約需 500 MB。
2. 把目前的 image 另外標記，回退時要用（一定要在 pull 之前做）：

   ```bash
   docker tag ghcr.io/holo-otaku/dst-backend:release dst-backend:pre-seaweedfs
   ```

3. 在 `.env` 加上 S3 金鑰（自己產生，SeaweedFS 和 backend 都讀這兩行）。沒加的話，下一步之後所有 `docker compose` 指令都會拒絕執行：

   ```bash
   printf '\nS3_ACCESS_KEY=%s\nS3_SECRET_KEY=%s\n' "$(openssl rand -hex 10)" "$(openssl rand -hex 24)" >> .env
   ```

4. 更新這個 repo 和 image。**這一步之後到停機切換前，不要執行 `docker compose up -d backend`**，
   否則新版會在圖片搬完前上線：

   ```bash
   git pull
   docker compose pull backend seaweedfs
   ```

5. 啟動 SeaweedFS（會自動建立 bucket），先在線上搬第一次。舊系統可以繼續使用：

   ```bash
   docker compose up -d --wait seaweedfs
   docker compose run --rm --no-deps backend python -m scripts.images_seaweedfs push
   ```

   - 列出「兩邊都沒有檔案」：這些圖在舊系統就已經開不了（資料列還在、檔案不見），搬移不會讓它變好或變壞。
     **2026-12-21 檢查正式機是 0 筆（3,353 筆資料列都有檔案），所以正常不會出現；出現就先查原因**，例如 `./images` 沒有掛對。
     查清楚確定救不回來，才在後面的指令加上 `--allow-missing`。
   - 出現「檔名有問題」或「比對不符」：停下來處理，不要繼續。

## 停機切換

1. 停後端，之後不會再有寫入：`docker compose stop backend`
2. 備份：

   ```bash
   docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' | gzip > backup/pg-pre-seaweedfs-$(date +%Y%m%d-%H%M).sql.gz
   tar czf backup/images-pre-seaweedfs-$(date +%Y%m%d-%H%M).tgz images
   ls -lh backup/
   ```

3. 補搬第一次之後新增的圖片，最後一行要是「完成」，而且「比對不符 0」：

   ```bash
   docker compose run --rm --no-deps backend python -m scripts.images_seaweedfs push
   ```

   「遺失」不是 0（或比事前準備時多）就不要繼續。

4. 啟動新版。`web` 一定要重建：nginx 會記住 backend 的舊 IP（不重建會整站 502），也才會讀到新的上傳上限：

   ```bash
   docker compose up -d backend
   docker compose up -d --no-deps --force-recreate web
   curl -s http://localhost/api/health
   ```

## 驗證

- [ ] 舊產品的圖片顯示正常
- [ ] 新增、換圖、移除圖片、複製產品；上傳一張 2 MB 以上的圖片
- [ ] 匯出 Excel（含圖片）
- [ ] 沒有 `limit-field.read` 的帳號看不到限制欄位的圖片
- [ ] `docker compose logs --tail=100 backend` 沒有 Traceback

## 回退

切換後在新版做的修改和新上傳的圖片都會保留。資料庫不用還原。

```bash
docker compose stop backend
# 把切換後新增的圖片抓回 ./images（用新版 image，一定要在 tag 之前做）
docker compose run --rm --no-deps backend python -m scripts.images_seaweedfs pull
docker tag dst-backend:pre-seaweedfs ghcr.io/holo-otaku/dst-backend:release
docker compose up -d backend
docker compose up -d --no-deps --force-recreate web
```

之後要再切換一次時，從「停機切換」重做即可，只會補搬差額。

## 之後

- **備份**：圖片不在 `./images` 了，只備份那個資料夾會漏掉新圖。改用 `pull`，只會抓還沒有的檔案：

  ```bash
  mkdir -p backup/files
  docker compose run --rm --no-deps -v "$PWD/backup/files:/backup" backend python -m scripts.images_seaweedfs pull /backup
  ```

- **從備份還原**（SeaweedFS 資料毀損時）：停 backend，啟動空的 `seaweedfs`，再把備份資料夾掛成來源：

  ```bash
  docker compose run --rm --no-deps -v "$PWD/backup/files:/usr/app/img" backend python -m scripts.images_seaweedfs push
  ```

- **大量寫入（還原、再次搬移）很慢時**：正式機是傳統硬碟，每個檔案都要等落地，一秒約 1 個。
  來源檔案還在，可以先關掉 fsync，`push` 完成後寫入磁碟再開回來（最後一行要看到 `"fsync":  true`）：

  ```bash
  fsync() { docker compose exec -T seaweedfs sh -c "echo 'fs.configure -locationPrefix=/buckets/dst/ -fsync=$1 -apply' | weed shell 2>&1 | grep fsync"; }
  fsync false
  # 在這裡執行 push
  sync
  fsync true
  ```

- SeaweedFS 重啟後約 3 秒可以看圖、約 20 秒後才能上傳，這段時間上傳會失敗，但不會留下壞資料。
- 只重啟 backend 之後如果出現 502，執行 `docker compose restart web`。
- 穩定運作一段時間、而且 `backup/files` 有在更新之後，才刪除 `./images` 的內容與
  `dst-backend:pre-seaweedfs`。刪除後就只能靠 `pull` 回退。
