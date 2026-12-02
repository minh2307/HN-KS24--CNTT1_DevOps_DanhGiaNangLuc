# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Sơn Minh
Mã sinh viên: B24DTCN431
Lớp: CNTT1
Repository: https://github.com/minh2307/HN-KS24--CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [x] 4.2.3 CI

> Ghi chú trung thực mốc thời gian: trong Pha 2 (có hỗ trợ AI), đã hoàn thiện tiếp `4.2.2` (`docker-compose.yml`, `.env.example` ở gốc), sửa `4.2.3` (`.github/workflows/ci.yml` để chạy test thật và xuất artifact `shoplite-jar`), và bổ sung `ARG APP_VERSION` vào `app/Dockerfile` phục vụ tiêu chí nâng cao `4.3.4`.

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` không khởi tạo được, thoát với lỗi `Error: Database is uninitialized and superuser password is not specified` (xem qua `docker compose -f junior/docker-compose.yml logs db`). | `junior/.env.example` và `junior/.env` đặt tên biến là `DB_PASSWORD`, nhưng `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` nên giá trị bị rỗng. | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` và dùng `${DB_NAME:-shoplite}`, `${DB_USER:-shoplite}` đồng bộ cho `db` và `app`. | `env DB_PASSWORD=doi_mat_khau_nay docker compose -f junior/docker-compose.yml config` và `pg_isready -h 127.0.0.1 -U shoplite -d shoplite` trả về kết nối sẵn sàng. |
| 2 | `app` không kết nối được PostgreSQL (`UnknownHostException: postgres`, xem qua `docker compose -f junior/docker-compose.yml logs app`). | `junior/docker-compose.yml` gán `DB_HOST: postgres`, trong khi tên dịch vụ database trong Compose là `db`. | Đổi `DB_HOST: db` và khai báo `DB_PORT: 5432` trong dịch vụ `app`. | Gọi `GET /actuator/health` qua `proxy` trả `{"status":"UP","components":{"db":{"status":"UP","details":{"database":"PostgreSQL",...}}}}`. |
| 3 | `proxy` lỗi cấu hình khi khởi động: `nginx: [emerg] "server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem qua `docker compose -f junior/docker-compose.yml logs proxy`). | `junior/nginx/default.conf` là tệp virtual host (`server { ... }`), nhưng bị mount đè lên tệp cấu hình chính `/etc/nginx/nginx.conf`. | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`. | `docker run --rm --add-host app:127.0.0.1 -v "$PWD/junior/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro" nginx:1.27-alpine nginx -t` báo `syntax is ok` và `test is successful`. |
| 4 | Nginx không phân giải được upstream / trả `502 Bad Gateway` (`host not found in upstream "shop-app"`, xem qua `logs proxy`). | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;`, sai tên dịch vụ `app` trong Compose. | Sửa `proxy_pass http://app:8080;` và bổ sung `X-Forwarded-For`, `X-Forwarded-Proto`. | Kiểm thử qua Nginx: `GET /api/products` trả HTTP `200`, `POST /api/products` trả `201`, `GET /actuator/health` trả `UP` (`db` `UP`). |
| 5 | `db` và `app` thiếu `healthcheck`; `app` khởi động ngay trước khi PostgreSQL kịp mở cổng TCP trên volume trống nên dễ lỗi và khởi động lại. Đồng thời hoàn thiện phần nâng cao (`4.3.4 a, b`). | `depends_on: - db` chỉ chờ container chạy chứ chưa chờ PostgreSQL sẵn sàng; thiếu `healthcheck`, `network`, `restart`, và giới hạn RAM cho `app`. | Thêm `healthcheck` cho `db` (`pg_isready -h 127.0.0.1 ...`) và `app` (`wget -qO- http://127.0.0.1:8080/actuator/health \| grep -q '"status":"UP"'`); dùng `depends_on: db: condition: service_healthy` (và `proxy` chờ `app` `service_healthy`); thêm `restart: unless-stopped` cho cả 3 dịch vụ, chỉ `proxy` mở cổng `8080:80`, khai báo `networks: shoplite-km-net`, giới hạn RAM `app` `512M`. | `docker compose -f junior/docker-compose.yml config` hợp lệ; kiểm tra `docker inspect` thấy `RestartCount=0`, `HostConfig.Memory=536870912`. |

### Pipeline phát hành (release.yml) & hoàn thiện 4.2: lỗi đã sửa

1. **Sai sự kiện kích hoạt (`release.yml`)**: `on.push.branches: ['release-*']` chỉ chạy khi push nhánh tên `release-*`, không chạy khi push tag. Đã sửa thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền đẩy package lên GHCR (`release.yml`)**: Bổ sung `permissions: contents: read` và `packages: write` để `GITHUB_TOKEN` có quyền push image lên `ghcr.io`.
3. **Bước `Test` sai thư mục và chưa tách điều kiện chặn push (`release.yml`)**: `./gradlew test` trước đây chạy ở thư mục gốc (không có `gradlew`). Đã tách job `test` với `working-directory: app`, cache Gradle qua `actions/setup-java@v4`, chạy `./gradlew test --no-daemon`, và đặt `needs: test` cho job `image` để chỉ build & đẩy image khi test xanh (`4.3.4 c`).
4. **Chuẩn hóa tên owner chữ thường, thêm tag `latest` và truyền `APP_VERSION` (`release.yml` + `app/Dockerfile`)**: Chuyển `github.repository_owner` sang chữ thường, đẩy cả 2 tag `ghcr.io/<owner>/shoplite-km:<tag>` và `:latest` (`4.3.4 c`), đồng thời thêm `ARG APP_VERSION=dev` / `ENV APP_VERSION=${APP_VERSION}` vào `app/Dockerfile` và truyền `build-args: APP_VERSION=<tag>` để `GET /api/version` trả đúng tên tag phát hành (`4.3.4 d`).
5. **Hoàn thiện phần 4.2 còn dở**:
   - Tạo `docker-compose.yml` và `.env.example` ở thư mục gốc với đúng 4 khóa (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `WEB_PORT`), khai báo `volume` và `network` ở cấp gốc, ánh xạ biến sang `db` (`POSTGRES_*`) và `app` (`DB_*`), chờ `db` healthy (`4.2.2`).
   - Sửa `.github/workflows/ci.yml`: chạy đúng nhánh `main`, bỏ cờ `-x test` để chạy `./gradlew test --no-daemon` rồi `./gradlew bootJar --no-daemon`, và đổi tên artifact upload thành `shoplite-jar` trỏ tới `app/build/libs/shoplite.jar` (`4.2.3`).

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Rà soát trạng thái hiện tại của repo trước khi làm Pha 2 và đề xuất các bước cần hoàn thiện (bao gồm phần còn dở 4.2 và phần nâng cao 4.3.4). | AI đối chiếu đề bài và repo, chỉ ra `4.2.2` còn thiếu `docker-compose.yml` + `.env.example` ở gốc, `ci.yml` đang có `-x test` và sai tên artifact (`backend-jars`), cùng 5 lỗi trong `junior/` và các lỗi trong `release.yml`. | **Giữ** toàn bộ chẩn đoán kỹ thuật; xác nhận rõ việc hoàn thiện `4.2.2`/`4.2.3` diễn ra ở Pha 2 và ghi trung thực trong `bai_lam.md`. |
| 2 | Sửa `app/Dockerfile`, tạo `docker-compose.yml` + `.env.example` ở gốc và sửa `ci.yml` đạt tiêu chí `4.2` + `4.3.4 d`. | AI gợi ý giữ multi-stage `jlink` (~205 MB < 300 MB, user `shop`), thêm `ARG APP_VERSION=dev` / `ENV APP_VERSION=${APP_VERSION}` ở cuối `app/Dockerfile`; tạo Compose gốc với `volume` + `network` và sửa `ci.yml` chạy `./gradlew test`, `./gradlew bootJar`, artifact `shoplite-jar`. | **Giữ** sau khi tự kiểm chứng build `shoplite` (`Size=205178861` bytes), chạy container profile `local` xác nhận `/actuator/health` `UP`, `/api/version` trả `dev` và `release-1`, và chạy `gradle test bootJar` trong container JDK 17 thành công. |
| 3 | Chẩn đoán và sửa toàn bộ lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf`, bổ sung healthcheck và cấu hình nâng cao `4.3.4 a, b`. | AI sửa `POSTGRES_PASSWORD: ${DB_PASSWORD}`, `DB_HOST: db`, mount `/etc/nginx/conf.d/default.conf:ro`, `proxy_pass http://app:8080`, thêm healthcheck (`pg_isready -h 127.0.0.1` cho `db`, `wget` `/actuator/health` cho `app`), `depends_on` `service_healthy`, `restart: unless-stopped`, chỉ `proxy` mở cổng `8080`, và giới hạn `512M` cho `app`. | **Giữ** và bổ sung `-h 127.0.0.1` vào `pg_isready` để tránh báo sẵn sàng sớm qua Unix socket khi PostgreSQL đang `initdb`. Đã kiểm chứng `docker compose config`, `nginx -t`, và mô phỏng luồng 3 tầng qua proxy đạt `200`/`201`/`UP`. |
| 4 | Sửa `.github/workflows/release.yml` cho tag `release-*`, quyền GHCR, chỉ đẩy khi test xanh, có tag `latest`, và `APP_VERSION` theo tag. | AI đề xuất `on.push.tags: ['release-*']`, `permissions: packages: write`, tách job `test` và `image` (`needs: test`), lowercase `github.repository_owner`, `provenance: false`, build-arg `APP_VERSION`, đẩy 2 tag `<tag>` và `latest`. | **Giữ** vì đảm bảo chặt chẽ điều kiện test xanh trước khi build/push, tên image hợp chuẩn GHCR chữ thường, và giữ nguyên không sửa mã nguồn Java. |
| 5 | Giải quyết xung đột cổng `8080` khi test cục bộ trên máy dùng Snap Docker. | AI thử `docker rm -f` container `xenodochial_merkle` nhưng gặp lỗi `permission denied` do AppArmor của Snap Docker trên Ubuntu 24.04; AI chọn không can thiệp trái phép vào hệ thống/AppArmor, dùng `docker compose config`, `nginx -t`, và kiểm thử container tự thoát qua cổng `18080` thay thế. | **Giữ** giải pháp an toàn và ghi nhận rõ giới hạn kiểm thử cục bộ trên Snap Docker để kiểm chứng thêm trên GitHub Actions / Codespaces. |
