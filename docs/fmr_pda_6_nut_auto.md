# API PDA FMR: 6 nút Auto, nút Dừng, trạng thái xe FMR, trạng thái qua WebSocket

Tài liệu cho bên làm PDA. Mỗi nút được ghi riêng: Method, URL, Header, Body, Response.

## 0. Thông tin chung

- Máy chủ PDA (proxy): `http://192.168.10.44:8090`. Proxy nhận lệnh từ PDA rồi chuyển sang Vision
  `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/...`. Proxy không gọi RCS, không đụng tới AMR.
- IP của PDA phải có trong `pda_app/config.json` → `allowed_ips` (IP đơn hoặc dải, ví dụ `"192.168.11.0/24"`).
  Sửa file là có hiệu lực ngay, không cần restart. IP chưa được phép: **HTTP 403** (body là trang HTML, không phải JSON).
- Mọi lệnh POST: header `Content-Type: application/json`, body JSON UTF-8.
- App chạy trên trình duyệt (web) ở địa chỉ khác: proxy 8090 đã hỗ trợ CORS (trả lời `OPTIONS`, header `Access-Control-Allow-Origin: *`). Vision 8023 **không** có CORS, app web phải gọi qua proxy. App Android/iOS gốc không bị ảnh hưởng bởi CORS.
- Cả 7 nút dùng chung 1 API `POST /api/setMode`, chỉ khác `mode` và `profileId`.
- Trạng thái ô hàng: WebSocket `ws://192.168.10.44:8090/ws/status` (mục 9). `GET /api/status` chỉ để dự phòng.
- Trạng thái xe FMR (rảnh / đang chạy Auto nào, lệnh nào): `GET /api/robotStatus` (mục 10).
- PDA **chỉ có Auto**: không còn nút Manual (chuyến lẻ). `manualTask` đã bị gỡ, gọi vào sẽ nhận HTTP 404.
- `code` chỉ có 2 giá trị: `"0"` thành công, `"1"` lỗi / bị từ chối (giống RCS). Lý do nằm ở `data.reason` và `message` (mục 8).

| # | Nút | Method | URL | `mode` | `profileId` |
| --- | --- | --- | --- | --- | --- |
| 1 | 3T → Coil | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `3T_COIL` |
| 2 | Coil → 3T | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `COIL_3T` |
| 3 | Coil Assy → WH (lấy 3 xe) | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `COIL_WH_3` |
| 4 | Coil Assy → WH (lấy 4 xe) | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `COIL_WH_4` |
| 5 | WH → Coil Assy (trả cụm 1–3) | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `WH_COIL_3` |
| 6 | WH → Coil Assy (trả cụm 4–7) | POST | `http://192.168.10.44:8090/api/setMode` | `auto` | `WH_COIL_4` |
| 7 | Dừng Auto | POST | `http://192.168.10.44:8090/api/setMode` | `manual` | (không gửi) |
| – | Trạng thái (chính) | WebSocket | `ws://192.168.10.44:8090/ws/status` | | |
| – | Trạng thái (dự phòng) | GET | `http://192.168.10.44:8090/api/status` | | |
| – | Trạng thái xe FMR | GET | `http://192.168.10.44:8090/api/robotStatus` | | |

### Các trường trong body

| Trường | Kiểu dữ liệu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| `reqCode` | `string` (≤ 32 ký tự) | Có | Mã lệnh, mỗi lần bấm tạo 1 mã mới (ví dụ `PDA01-20261215-0001`). Vision trả lại đúng mã này |
| `reqTime` | `string` | Không | Thời gian gửi lệnh, định dạng `YYYY-MM-DD hh:mm:ss` |
| `clientCode` | `string` | Không | Mã thiết bị PDA, ví dụ `PDA01` |
| `account` | `string` | Nên có | Tên người bấm, chỉ dùng để ghi log (không có mật khẩu) |
| `mode` | `string` | Có | `auto` (6 nút Auto) hoặc `manual` (nút Dừng) |
| `profileId` | `string` | Có khi `auto` | Mã luồng, xem bảng trên |

Proxy chỉ giữ 6 trường trên và cắt mỗi trường còn tối đa 32 ký tự. Các trường khác bị bỏ.

---

## 1. Nút 3T → Coil

- **Lấy:** 3T 3 → 1, rồi 6 → 4, rồi 9 → 7
- **Trả:** Coil ô trống số nhỏ nhất, 1 → 5
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0001",
  "reqTime": "2026-12-15 14:00:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "3T_COIL"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0001",
  "reqTime": "2026-12-15 14:00:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "3T_COIL",
           "status": "auto_started:3T_COIL", "sources": "3T_3, 3T_2, 3T_1"}
}
```

**Response từ chối (HTTP 400)**, ví dụ 3T không có xe nào:

```json
{
  "code": "1",
  "message": "Điểm lấy không có xe",
  "reqCode": "PDA01-20261215-0001",
  "reqTime": "2026-12-15 14:00:01",
  "data": {"accepted": false, "reason": "no_source_trolley", "mode": "manual", "profileId": "3T_COIL", "status": "manual_mode"}
}
```

Lý do từ chối hay gặp ở nút này: `no_source_trolley` (3T trống), `no_empty_destination` (Coil 1–5 đầy). Bảng đầy đủ ở mục 8.

---

## 2. Nút Coil → 3T

- **Lấy:** Coil 5 → 1
- **Trả:** 3T 7 → 9, rồi 4 → 6, rồi 1 → 3
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0002",
  "reqTime": "2026-12-15 14:05:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "COIL_3T"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0002",
  "reqTime": "2026-12-15 14:05:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "COIL_3T",
           "status": "auto_started:COIL_3T", "sources": "Coil_5, Coil_4, Coil_3"}
}
```

**Response từ chối (HTTP 400)**, ví dụ 3T đã đầy:

```json
{
  "code": "1",
  "message": "Điểm trả đã đầy, không còn ô trống",
  "reqCode": "PDA01-20261215-0002",
  "reqTime": "2026-12-15 14:05:01",
  "data": {"accepted": false, "reason": "no_empty_destination", "mode": "manual", "profileId": "3T_COIL", "status": "manual_mode"}
}
```

Lý do từ chối hay gặp: `no_source_trolley` (Coil 1–5 trống), `no_empty_destination` (3T đầy).

---

## 3. Nút Coil Assy → WH (lấy 3 xe)

- **Lấy:** Coil Assy 3 → 1
- **Trả:** WH 3, 4, 1, 2
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0003",
  "reqTime": "2026-12-15 14:10:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "COIL_WH_3"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0003",
  "reqTime": "2026-12-15 14:10:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "COIL_WH_3",
           "status": "auto_started:COIL_WH_3", "sources": "CO_3, CO_2, CO_1"}
}
```

**Response từ chối (HTTP 400)**, ví dụ FMR đang chạy chuyến khác:

```json
{
  "code": "1",
  "message": "FMR đang chạy chuyến 3T 2 → Coil 3, chờ chuyến xong rồi bấm lại",
  "reqCode": "PDA01-20261215-0003",
  "reqTime": "2026-12-15 14:10:01",
  "data": {"accepted": false, "reason": "busy:task_running:FMR23TA2COIL320261215135933", "mode": "manual",
           "profileId": "3T_COIL", "status": "waiting_task:FMR23TA2COIL320261215135933:2"}
}
```

Lý do từ chối hay gặp: `no_source_trolley` (Coil Assy 1–3 trống), `no_empty_destination` (WH đầy), `busy:...`.

---

## 4. Nút Coil Assy → WH (lấy 4 xe)

- **Lấy:** Coil Assy 7 → 4
- **Trả:** WH 3, 4, 1, 2
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0004",
  "reqTime": "2026-12-15 14:15:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "COIL_WH_4"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0004",
  "reqTime": "2026-12-15 14:15:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "COIL_WH_4",
           "status": "auto_started:COIL_WH_4", "sources": "CO_7, CO_6, CO_5, CO_4"}
}
```

**Response từ chối (HTTP 400)**, ví dụ đang chạy Auto khác:

```json
{
  "code": "1",
  "message": "Đang chạy Auto Coil Assy → WH (lấy 3 xe), bấm Dừng Auto trước rồi chọn Auto khác",
  "reqCode": "PDA01-20261215-0004",
  "reqTime": "2026-12-15 14:15:01",
  "data": {"accepted": false, "reason": "busy:auto_running:COIL_WH_3", "mode": "auto", "profileId": "COIL_WH_3",
           "status": "auto_started:COIL_WH_3"}
}
```

Lý do từ chối hay gặp: `no_source_trolley` (Coil Assy 4–7 trống), `no_empty_destination` (WH đầy), `busy:auto_running:...`.

---

## 5. Nút WH → Coil Assy (trả cụm 1–3)

- **Lấy:** WH 2, 1, 4, 3
- **Trả:** Coil Assy ô trống số nhỏ nhất, 1 → 3
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0005",
  "reqTime": "2026-12-15 14:20:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "WH_COIL_3"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0005",
  "reqTime": "2026-12-15 14:20:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "WH_COIL_3",
           "status": "auto_started:WH_COIL_3", "sources": "WH_2, WH_1, WH_4, WH_3"}
}
```

**Response từ chối (HTTP 400)**, ví dụ camera chưa thấy rõ ô WH_1:

```json
{
  "code": "1",
  "message": "Camera chưa thấy rõ ô lấy WH 1, dọn vật che (người, xe đẩy) rồi bấm lại",
  "reqCode": "PDA01-20261215-0005",
  "reqTime": "2026-12-15 14:20:01",
  "data": {"accepted": false, "reason": "camera_unknown:WH_1", "mode": "manual", "profileId": "COIL_WH_4", "status": "manual_mode"}
}
```

Lý do từ chối hay gặp: `no_source_trolley` (WH trống), `no_empty_destination` (Coil Assy 1–3 đầy), `camera_unknown:...`.

---

## 6. Nút WH → Coil Assy (trả cụm 4–7)

- **Lấy:** WH 2, 1, 4, 3
- **Trả:** Coil Assy ô trống số nhỏ nhất, 4 → 7
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body:**

```json
{
  "reqCode": "PDA01-20261215-0006",
  "reqTime": "2026-12-15 14:25:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "auto",
  "profileId": "WH_COIL_4"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0006",
  "reqTime": "2026-12-15 14:25:01",
  "data": {"accepted": true, "reason": "ok", "mode": "auto", "profileId": "WH_COIL_4",
           "status": "auto_started:WH_COIL_4", "sources": "WH_2, WH_1"}
}
```

**Response từ chối (HTTP 400)**, ví dụ Coil Assy 4–7 đã đầy:

```json
{
  "code": "1",
  "message": "Điểm trả đã đầy, không còn ô trống",
  "reqCode": "PDA01-20261215-0006",
  "reqTime": "2026-12-15 14:25:01",
  "data": {"accepted": false, "reason": "no_empty_destination", "mode": "manual", "profileId": "WH_COIL_3", "status": "manual_mode"}
}
```

Lý do từ chối hay gặp: `no_source_trolley` (WH trống), `no_empty_destination` (Coil Assy 4–7 đầy).

---

## 7. Nút Dừng Auto

- **Tác dụng:** Vision không gửi chuyến mới. Chuyến FMR đang chạy vẫn chạy xong (Dừng **không** hủy lệnh trên RCS).
- **Method:** `POST`
- **URL:** `http://192.168.10.44:8090/api/setMode`
- **Header:** `Content-Type: application/json`

**Request Body** (không gửi `profileId`):

```json
{
  "reqCode": "PDA01-20261215-0007",
  "reqTime": "2026-12-15 14:30:00",
  "clientCode": "PDA01",
  "account": "OP1",
  "mode": "manual"
}
```

**Response tiếp nhận (HTTP 200):**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261215-0007",
  "reqTime": "2026-12-15 14:30:01",
  "data": {"accepted": true, "reason": "ok", "mode": "manual", "profileId": "3T_COIL", "status": "manual_mode"}
}
```

- Nút Dừng luôn được nhận, kể cả khi FMR đang chạy. Chỉ bị từ chối khi body sai (`invalid_json_body`, `invalid_mode`).
- `data.profileId` sau khi Dừng là luồng cũ, không có ý nghĩa. PDA chỉ cần xem `data.mode = "manual"`.

---

## 8. Response chung và lý do từ chối

| HTTP | `code` | Ý nghĩa | PDA làm gì |
| --- | --- | --- | --- |
| 200 | `"0"` | Vision tiếp nhận lệnh | Hiện "Đã bật Auto ..." / "Đã dừng" |
| 400 | `"1"` | Bị từ chối, **không** có lệnh nào gửi sang RCS | Hiện lý do (bảng dưới) |
| 502 | `"1"` | Proxy không gọi được Vision (`data.reason = "vision_unreachable"`) | Xem trạng thái trước khi bấm lại |
| 404 | `"1"` | Sai URL hoặc sai method (`data.reason = "unsupported"`) | Lỗi phía PDA |
| 403 | (trang HTML) | IP PDA chưa có trong `allowed_ips` | Báo kỹ thuật thêm IP |

Cách đọc lỗi: **PDA hiện thẳng `message`**, Vision và proxy đã viết sẵn câu tiếng Việt cho công nhân.

1. `code == "0"`: thành công. Mọi `code` khác `"0"` là lỗi, PDA không cần phân biệt thêm theo `code`.
2. `message`: câu tiếng Việt để **hiển thị** (ví dụ "FMR đang chạy chuyến Coil 2 → 3T 4, chờ chuyến xong rồi bấm lại").
3. `data.reason`: mã máy, dùng cho **logic** của PDA (ví dụ khóa nút khi `busy:...`), ghi log, báo kỹ thuật. Mã có phần đuôi
   (vd `busy:task_running:FMR23...`): tách theo dấu `:` rồi so phần đầu (và phần thứ 2 với `busy`), không so nguyên chuỗi.

```js
if (j.code === '0') {
  // thành công
} else {
  hien('Lệnh không được gửi: ' + j.message);          // câu tiếng Việt có sẵn
  var ma = (j.data && j.data.reason) || '';           // vd "busy:task_running:FMR23..." để ghi log / xử lý
}
```

Ví dụ response khi FMR đang chạy nốt chuyến (đã bấm Dừng, bấm Auto khác ngay):

```json
{
  "code": "1",
  "message": "FMR đang chạy chuyến Coil 2 → 3T 4, chờ chuyến xong rồi bấm lại",
  "reqCode": "PDA01-20261225-0012",
  "reqTime": "2026-12-25 15:10:02",
  "data": {"accepted": false, "reason": "busy:task_running:F14RTCOIL23TA420261225150455", "mode": "manual",
           "profileId": "3T_COIL", "status": "waiting_task:F14RTCOIL23TA420261225150455:2"}
}
```

| `data.reason` | `message` (tiếng Việt, PDA hiện nguyên) |
| --- | --- |
| `no_source_trolley` | Điểm lấy không có xe |
| `no_empty_destination` | Điểm trả đã đầy, không còn ô trống |
| `busy:task_running:<taskCode>` | FMR đang chạy chuyến `<ô lấy>` → `<ô trả>`, chờ chuyến xong rồi bấm lại (đổi tầng: "FMR đang đổi tầng 1F → 2F, chờ xong rồi bấm lại") |
| `busy:auto_running:<profileId>` | Đang chạy Auto `<tên luồng>`, bấm Dừng Auto trước rồi chọn Auto khác |
| `vision_not_ready` | Camera chưa sẵn sàng, thử lại sau vài giây |
| `camera_unknown:<ô>,<ô>` | Camera chưa thấy rõ ô lấy `<ô>`, dọn vật che (người, xe đẩy) rồi bấm lại |
| `<ô>:camera_unknown` | Camera chưa thấy rõ ô trả `<ô>`, dọn vật che (người, xe đẩy) rồi bấm lại |
| `blocked_bind_guard:...` | Dữ liệu RCS lệch với camera, báo kỹ thuật |
| `profileId_required` | Thiếu mã luồng Auto profileId (lỗi phía PDA) |
| `unknown_profile` | Mã luồng Auto profileId không đúng (lỗi phía PDA) |
| `invalid_mode` | mode phải là auto hoặc manual (lỗi phía PDA) |
| `invalid_json_body` | Dữ liệu gửi lên không phải JSON hợp lệ (lỗi phía PDA) |
| `vision_unreachable` | Không gọi được Vision (máy chủ không trả lời). Lệnh chưa chắc đã tới, xem trạng thái trước khi bấm lại (`data.detail` = lỗi mạng) |
| `unsupported` | Sai đường dẫn hoặc sai method, dùng /api/setMode, /api/status, /api/robotStatus (lỗi phía PDA) |
| mã khác | Vision từ chối lệnh (mã: `<mã>`) |

Tên ô trong `message` là tên trên màn hình PDA: `3T 1..9`, `Coil 1..5`, `Coil Assy 1..7`, `WH 1..4`.

Các lỗi `profileId_required`, `unknown_profile`, `invalid_mode`, `invalid_json_body`, `vision_unreachable`, `unsupported` do proxy trả về luôn,
không tới Vision: body chỉ có `code`, `message`, `data` (không có `reqCode`, `reqTime`).

---

## 9. Trạng thái ô hàng qua WebSocket

PDA mở 1 kết nối WebSocket và **chỉ nghe**, không cần gửi gì.

- **URL:** `ws://192.168.10.44:8090/ws/status`
- **Method:** `GET` + `Upgrade: websocket` (WebSocket chuẩn RFC 6455; trình duyệt, Postman, OkHttp... đều dùng được)
- **Body:** không có
- **Allowlist:** giống các lệnh khác (`allowed_ips`). Bị chặn thì nhận HTTP 403, kết nối không mở được.

Cách hoạt động:

- Ngay khi kết nối, proxy gửi 1 bản tin trạng thái hiện tại.
- Sau đó proxy chỉ gửi khi trạng thái **thay đổi** (FMR chạy chuyến mới, ô hàng có/hết xe, đổi mode...). Không đổi thì không gửi.
- Proxy hỏi Vision 3 giây/lần (`ws_poll_sec` trong `pda_app/config.json`) và dùng chung cho mọi PDA: 1 hay 20 PDA thì Vision cũng chỉ bị hỏi 3 giây/lần. Khi không có PDA nào mở, proxy không hỏi Vision.
- Proxy gửi ping 25 giây/lần, trình duyệt tự trả pong. PDA im lặng quá 60 giây thì proxy đóng kết nối.
- Tối đa 20 kết nối (`ws_max_clients`). Quá số này: HTTP 503.

Mỗi bản tin (text frame) giống hệt response của `GET /api/status`:

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "",
  "reqTime": "2026-12-15 14:02:41",
  "data": {
    "mode": "auto",
    "profileId": "3T_COIL",
    "status": "waiting_task:FMR23TA2COIL320261215135933:2",
    "dryRun": false,
    "activeTask": {"taskCode": "FMR23TA2COIL320261215135933", "kind": "auto", "from": "3T_2", "to": "Coil_3",
                   "taskTyp": "FMR2", "rcsStatus": "2"},
    "pendingManual": null,
    "robotFloor": "1F",
    "autoRun": {"profileId": "3T_COIL", "tasksSent": 2, "round": 1, "waitEndsAt": ""},
    "lastAuto": {"profileId": "3T_COIL", "finishReason": "wait_timeout:destination_full", "tasksSent": 3,
                 "finishedAt": "2026-12-15 10:49:56"},
    "lastTask": {"taskCode": "FMR23TA3COIL120261215135131", "kind": "auto", "from": "3T_3", "to": "Coil_1",
                 "taskTyp": "FMR2", "rcsStatus": "9"},
    "occupied": "3T_1, 3T_2, 3T_4, 3T_5, 3T_7, Coil_1, Coil_2, CO_2, CO_4, CO_6, CO_7",
    "empty": "3T_3, 3T_6, 3T_8, 3T_9, Coil_3, Coil_4, Coil_5, CO_1, CO_3, CO_5, WH_1, WH_2, WH_3, WH_4",
    "unknown": ""
  }
}
```

Mã mẫu (JavaScript, chạy được trên trình duyệt PDA):

```js
var ws = null;
function ketNoi() {
  ws = new WebSocket('ws://192.168.10.44:8090/ws/status');
  ws.onmessage = function (e) {
    var j = JSON.parse(e.data);
    if (j.code === '0') { hienTrangThai(j.data); } else { hienMatKetNoi(j.message); }
  };
  ws.onclose = function () {
    hienMatKetNoi('websocket');
    setTimeout(ketNoi, 10000);   // 10 giây sau nối lại; trong lúc chờ có thể GET /api/status
  };
}
ketNoi();
```

Thử bằng Postman: New → WebSocket → URL `ws://192.168.10.44:8090/ws/status` → Connect. Máy chạy Postman phải có IP trong `allowed_ips`.

Dự phòng khi không dùng được WebSocket: `GET http://192.168.10.44:8090/api/status`, không có body, response như trên. Hỏi **không nhanh hơn 3 giây/lần**.

### Các trường trong `data`

| Trường | Ý nghĩa | Cần chú ý |
| --- | --- | --- |
| `mode` | `auto` / `manual` | `auto` **chưa chắc** đang chạy, phải xem thêm `autoRun` |
| `profileId` | Luồng của lần bấm Auto gần nhất | Khi `mode = manual` thì bỏ qua trường này |
| `autoRun` | Auto đang chạy (`tasksSent` = số chuyến đã gửi) | `null` = không có Auto nào chạy |
| `autoRun.waitStartedAt` / `autoRun.waitEndsAt` | Giờ Vision bắt đầu đếm 5 phút / giờ Auto tự tắt nếu vẫn không có việc | Rỗng = không đếm ngược. Chỉ có khi xe rảnh và không đủ điều kiện chạy (mục 10). PDA bấm giờ từ `waitStartedAt` |
| `autoRun.waitReason` | Lý do chờ, giống `robotStatus` (mục 10) | Rỗng khi không đếm ngược |
| `activeTask` | Chuyến FMR đang chạy | `null` = FMR rảnh. `kind = floor_switch` là lệnh đổi tầng (`from`/`to` = `1F`/`2F`) |
| `activeTask.rcsStatus` | Trạng thái lệnh trên RCS | `1` tạo, `2` đang chạy, `9` xong, `5` bị hủy |
| `pendingManual` | Luôn `null` (PDA không còn Manual) | Bỏ qua |
| `robotFloor` | Tầng FMR đứng lần cuối Vision biết | `1F` / `2F`, có thể rỗng khi chưa biết |
| `lastAuto.finishReason` | Vì sao lần Auto trước kết thúc | Xem bảng lý do kết thúc bên dưới |
| `lastTask` | Chuyến vừa xong / vừa lỗi gần nhất | `rcsStatus = 5`: chuyến đó bị hủy |
| `occupied` / `empty` / `unknown` | Ô có xe / ô trống / camera chưa rõ | Là **chuỗi** nối bằng `", "`, không phải mảng |
| `status` | Trạng thái nội bộ của Vision | Chỉ để ghi log / báo kỹ thuật, không dùng để tô màu |
| `dryRun` | `true` = chế độ thử, không gửi RCS | Trên máy thật luôn là `false` |

### Cần chú ý (5 điểm chính)

1. **Đang chạy Auto = `mode == "auto"` VÀ `autoRun != null`.** Khi lệnh bị hủy trên RCS, Auto dừng nhưng `mode` vẫn là `auto`, `autoRun = null`,
   `status = stopped_task_canceled:...`. Lúc đó PDA hiện "Auto đã dừng", người dùng bấm Dừng (hoặc bấm lại nút Auto) để chạy tiếp.
   Auto hết việc bình thường (chờ quá 5 phút) thì Vision tự chuyển `mode` về `manual`.
2. **`occupied` / `empty` / `unknown` là chuỗi, phải tách theo dấu phẩy** (`"3T_1, 3T_2".split(", ")`).
   Tên ô là tên hiển thị: `3T_1..9`, `Coil_1..5`, `CO_1..7` (Coil Assy), `WH_1..4`. Đây **không** phải mã bind trên RCS
   (`3T_A1`, `COIL_1`, `CoilAssy_1`, `WH_1`), PDA không cần biết mã RCS.
3. **`unknown` khác rỗng là camera chưa chắc** (xe bị che, người đứng trước camera). Tô màu xám, không tô là ô trống.
   Bấm Auto khi ô lấy / ô trả đang `unknown` sẽ bị từ chối `camera_unknown:...`.
   Camera cần vài giây mới đổi trạng thái: công nhân vừa đặt xe thì chờ vài giây rồi mới bấm Auto.
4. **`code` khác `"0"` thì không được vẽ trạng thái.** Khi Vision không trả lời, bản tin có `code = "1"` và `data.reason = "vision_unreachable"` (không có `mode`, ô hàng...):
   PDA phải hiện "Mất kết nối" và giữ nguyên màn hình cũ (ghi rõ là dữ liệu cũ), không được hiểu là FMR rảnh hay ô trống.
5. **Mỗi bản tin là trạng thái đầy đủ, không phải phần thay đổi.** PDA thay toàn bộ màn hình bằng bản tin mới nhất.
   Mất WebSocket thì nối lại sau 10 giây; bản tin đầu tiên sau khi nối lại là trạng thái hiện tại, không cần lấy bù.

### Lý do Auto kết thúc (`lastAuto.finishReason`)

| `finishReason` | Ý nghĩa |
| --- | --- |
| `wait_timeout:source_empty` | Điểm lấy hết xe, chờ 5 phút không có xe mới |
| `wait_timeout:destination_full` | Điểm trả đầy, chờ 5 phút không có chỗ trống |
| `wait_timeout:camera_unknown` | Camera không rõ ô lấy / ô trả suốt 5 phút |
| `sources_done` / `source_empty` / `destination_full` | Hết việc, luồng được cấu hình không chờ |
| `stopped_by_user` | Người dùng bấm Dừng Auto |

---

## 10. Trạng thái xe FMR: rảnh hay đang chạy Auto, lệnh nào

API ngắn để PDA biết xe FMR đang **rảnh** hay **đang chạy lệnh Auto**, và đang chạy **lệnh nào** (ô lấy → ô trả, mã lệnh RCS).

- **Method:** `GET`
- **URL:** `http://192.168.10.44:8090/api/robotStatus`
- **Header / Body:** không có
- **Allowlist:** giống các lệnh khác (`allowed_ips`).
- Hỏi **không nhanh hơn 3 giây/lần**. Nếu PDA đã nghe WebSocket (mục 9) thì đã có đủ thông tin này trong `activeTask` và `autoRun`,
  không cần gọi thêm.

**Response (HTTP 200)**, ví dụ đang chạy Auto 3T → Coil, chuyến 3T 2 → Coil 3:

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "",
  "reqTime": "2026-12-25 14:02:41",
  "data": {
    "state": "auto_running",
    "busy": true,
    "mode": "auto",
    "profileId": "3T_COIL",
    "tasksSent": 2,
    "task": {"taskCode": "FMR23TA2COIL320261225140212", "kind": "auto", "from": "3T_2", "to": "Coil_3",
             "taskTyp": "FMR2", "rcsStatus": "2"},
    "robotFloor": "1F",
    "waitTimeoutSec": 300,
    "waitStartedAt": "",
    "waitEndsAt": "",
    "waitReason": "",
    "waitSecondsLeft": 0
  }
}
```

**Response khi Auto bật, xe rảnh, điểm lấy hết xe → Vision bắt đầu đếm 5 phút** (tín hiệu để PDA bắt đầu bấm giờ):

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "",
  "reqTime": "2026-12-25 14:30:00",
  "data": {"state": "auto_waiting", "busy": false, "mode": "auto", "profileId": "COIL_3T", "tasksSent": 3, "task": null, "robotFloor": "1F",
           "waitTimeoutSec": 300, "waitStartedAt": "2026-12-25 14:29:12", "waitEndsAt": "2026-12-25 14:34:12",
           "waitReason": "source_empty", "waitSecondsLeft": 252}
}
```

**Response khi xe rảnh, Auto tắt:**

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "",
  "reqTime": "2026-12-25 14:10:05",
  "data": {"state": "idle", "busy": false, "mode": "manual", "profileId": "", "tasksSent": 0, "task": null, "robotFloor": "1F",
           "waitTimeoutSec": 300, "waitStartedAt": "", "waitEndsAt": "", "waitReason": "", "waitSecondsLeft": 0}
}
```

### `data.state`: 5 giá trị

| `state` | `busy` | Ý nghĩa | PDA hiện | Đồng hồ 5 phút |
| --- | --- | --- | --- | --- |
| `idle` | `false` | Auto tắt, xe rảnh | "FMR rảnh" | Không |
| `auto_running` | `true` | Auto đang bật, xe đang chạy 1 chuyến | "Đang chạy Auto `<profileId>`: `<from>` → `<to>`" | Không |
| `auto_checking` | `false` | Auto đang bật, xe vừa xong chuyến, Vision đang xem camera để gửi chuyến tiếp (vài giây) | "Auto `<profileId>`: chuẩn bị chuyến tiếp" | Không |
| `auto_waiting` | `false` | Auto đang bật, xe rảnh, **không đủ điều kiện chạy** (điểm lấy hết xe / điểm trả đầy...). Vision **đã bắt đầu đếm 5 phút** | "Auto `<profileId>` đang chờ, còn mm:ss" | **Có** |
| `finishing` | `true` | Đã bấm Dừng (hoặc Auto đã kết thúc), xe đang làm nốt chuyến cuối | "Đang làm nốt `<from>` → `<to>`" | Không |

### Các trường trong `data`

| Trường | Kiểu | Ý nghĩa |
| --- | --- | --- |
| `state` | `string` | Xem bảng trên |
| `busy` | `bool` | `true` = xe đang chạy 1 lệnh (`task` khác `null`) |
| `mode` | `string` | `auto` / `manual` (`manual` = Auto tắt) |
| `profileId` | `string` | Luồng Auto đang chạy (`3T_COIL`, `COIL_3T`, `COIL_WH_3`, `COIL_WH_4`, `WH_COIL_3`, `WH_COIL_4`). Rỗng khi không có Auto nào chạy |
| `tasksSent` | `int` | Số chuyến lần Auto này đã gửi sang RCS |
| `task` | `object` / `null` | Lệnh xe đang chạy. `null` = không chạy lệnh nào |
| `task.taskCode` | `string` | Mã lệnh trên RCS |
| `task.kind` | `string` | `auto` = chuyến chở xe; `floor_switch` = lệnh đổi tầng (khi đó `from` / `to` là `1F` / `2F`) |
| `task.from` / `task.to` | `string` | Ô lấy / ô trả, tên hiển thị (`3T_1..9`, `Coil_1..5`, `CO_1..7`, `WH_1..4`) |
| `task.taskTyp` | `string` | Mẫu lệnh RCS, chỉ để ghi log |
| `task.rcsStatus` | `string` | `created` vừa tạo (chưa hỏi RCS), `1` đã tạo, `2` đang chạy, `9` xong, `5` bị hủy |
| `robotFloor` | `string` | Tầng xe đứng lần cuối Vision biết: `1F` / `2F`, có thể rỗng khi chưa biết |
| `waitTimeoutSec` | `int` | Độ dài bộ đếm (giây), hiện là `300` = 5 phút. Luôn có |
| `waitStartedAt` | `string` | Giờ Vision **bắt đầu** đếm (`YYYY-MM-DD hh:mm:ss`). Chỉ có khi `state = "auto_waiting"`, rỗng ở mọi trạng thái khác |
| `waitEndsAt` | `string` | Giờ Auto tự tắt nếu vẫn không có việc = `waitStartedAt` + `waitTimeoutSec`. Rỗng = **không đếm ngược** |
| `waitSecondsLeft` | `int` | Số giây còn lại (Vision tính lúc trả lời). `0` khi không đếm ngược |
| `waitReason` | `string` | Vì sao đang chờ: `source_empty` (điểm lấy hết xe), `destination_full` (điểm trả đầy), `camera_unknown` (camera chưa rõ ô), `bind_guard` (RCS lệch camera), `robot_floor` (chưa biết tầng xe). Rỗng khi không chờ |

### Đếm ngược 5 phút: PDA tự bấm giờ theo tín hiệu của Vision

**Tín hiệu bắt đầu:** `state` chuyển sang `"auto_waiting"`. Vision chỉ trả `auto_waiting` khi **cả 3 điều kiện** cùng đúng:

1. Auto đang bật (`mode = "auto"`, có `profileId`).
2. Xe **hoàn toàn rảnh**: không chạy lệnh nào (`busy = false`, `task = null`).
3. **Không đủ điều kiện chạy chuyến tiếp**: điểm lấy hết xe / điểm trả đầy / camera chưa rõ (`waitReason`).

PDA làm như sau:

- Thấy `state = "auto_waiting"` lần đầu: **bắt đầu bấm giờ** `waitTimeoutSec` giây, tính **từ `waitStartedAt`**
  (không tính từ lúc PDA nhận được, vì PDA hỏi 3 giây/lần hoặc vừa nối lại WebSocket).
  Còn lại = `waitTimeoutSec − (giờ hiện tại − waitStartedAt)`.
- `waitStartedAt` không đổi suốt lần chờ đó. Nếu thấy `waitStartedAt` khác giá trị đang đếm thì đó là lần chờ mới: đếm lại từ giá trị mới.
- `state` rời khỏi `auto_waiting` (sang `auto_running`, `auto_checking`, `finishing`, `idle`): **dừng và xóa đồng hồ**.
- Hết giờ mà vẫn không có việc: Vision tự tắt Auto (`mode = "manual"`, `state = "idle"`, `lastAuto.finishReason = "wait_timeout:..."`).
  PDA không cần tự gửi lệnh gì.

Các trường hợp **không** đếm ngược:

- Xe đang chạy chuyến (`auto_running`), kể cả chuyến chạy lâu.
- Vừa xong 1 chuyến, Vision đang xem camera (`auto_checking`, vài giây).
- Đã bấm **Dừng Auto** (`finishing` hoặc `idle`). Bấm Dừng là tắt Auto ngay, không có 5 phút nào cả.

Ví dụ một lần chạy: `auto_running` → (xong chuyến) `auto_checking` → (còn xe) `auto_running` → ... → (hết xe) `auto_checking` →
`auto_waiting` (PDA bắt đầu đếm, `waitStartedAt = 14:29:12`) → công nhân đặt thêm xe → `auto_running` (PDA xóa đồng hồ) → ... →
`auto_waiting` (đếm lại từ `waitStartedAt` mới) → hết 5 phút → `idle`.

Qua WebSocket (mục 9): cùng tín hiệu nằm ở `autoRun.waitStartedAt` (khác rỗng = đang đếm). WebSocket không gửi số giây còn lại
(để không phải gửi mỗi giây), PDA tự tính từ `waitStartedAt` / `waitEndsAt`.

Lưu ý:

- `code` khác `"0"` (ví dụ `"1"` với `data.reason = "vision_unreachable"`) thì **không** được hiểu là xe rảnh: hiện "Mất kết nối".
- `state` chỉ nói về xe FMR. Muốn biết ô nào có xe / trống thì xem WebSocket hoặc `GET /api/status` (mục 9).

---

## 11. Lưu ý khi bấm nút

- Mỗi lần bấm phải có `reqCode` mới. Response trả lại đúng `reqCode` đó để PDA biết response thuộc lần bấm nào.
- HTTP 200 chỉ có nghĩa Vision tiếp nhận lệnh. FMR có chạy thật hay không thì xem `activeTask` trên WebSocket.
- Mỗi lúc chỉ chạy 1 Auto. Muốn đổi luồng: bấm Dừng, chờ `activeTask = null`, rồi bấm Auto khác.
  Bấm Auto khi FMR còn đang chạy chuyến cũ sẽ bị `busy:task_running:...`.
- Lúc bấm Auto, Vision kiểm tra ngay: điểm lấy có ≥ 1 xe và điểm trả còn ≥ 1 chỗ. Không đủ thì từ chối, không gửi gì sang RCS.
- Sau mỗi chuyến Vision xem lại camera: xe công nhân đặt thêm vào điểm lấy cũng được chở đi.
- Dừng không hủy chuyến đang chạy. Muốn hủy chuyến đang chạy phải hủy trên RCS.
- Đặt timeout phía PDA ≥ 12 giây (proxy chờ Vision tối đa 10 giây). Bị timeout hoặc 502: xem trạng thái rồi mới bấm lại,
  vì lệnh có thể đã tới Vision.
- Không bấm liên tiếp 2 lần: chờ response lần trước rồi mới cho bấm tiếp.

## 12. Gọi thẳng Vision (không qua proxy)

Nếu PDA không gọi qua proxy 8090:

- **Nút:** `POST http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/setMode`, body và response như trên,
  **trừ `code` khi bị từ chối:** Vision trả `"CONFIG_ERROR"` (chỉ proxy 8090 mới đổi thành `"1"`). PDA kiểm tra `code != "0"` thì cả 2 cách đều đúng.
- **Trạng thái:** `GET http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/status` và
  `GET http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/robotStatus`. WebSocket chỉ có ở proxy 8090.
- IP PDA phải có trong `allowlist` của `configs/auto_dispatch.json`. Vision chỉ đọc file này lúc khởi động, sửa xong phải restart Vision.
- Vision ghi mỗi lần gọi `GET status` vào log `control_api.jsonl` (khoảng 1 KB/lần). Nhiều PDA cùng tự hỏi 3 giây/lần sẽ làm log đầy nhanh;
  đi qua proxy + WebSocket thì chỉ có 1 luồng hỏi chung cho tất cả PDA.
