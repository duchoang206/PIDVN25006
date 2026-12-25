# API PDA gửi cho Vision để gửi lệnh lên RCS

## Tổng quan kết nối (URL – Method – Header – Request Body – Response)

| Mục | Thông số |
| --- | --- |
| **URL** | • **Auto / Dừng:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/setMode`<br>• **Status:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/status`<br>• **Trạng thái xe FMR:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/robotStatus` |
| **Method** | `POST` (cho Auto / Dừng); `GET` (cho Status và Trạng thái xe FMR) |
| **Header** | `Content-Type: application/json` *(Địa chỉ IP của PDA phải được thêm vào allowlist `configs/auto_dispatch.json` của Vision, nếu không sẽ nhận lỗi **HTTP 403**)* |
| **Request Body** | Dữ liệu JSON, tên trường viết theo kiểu `lowerCamel` (tương tự RCS-2000), gồm các trường chung + trường riêng của từng lệnh (`GET /status`, `GET /robotStatus` không có body) |
| **Response** | JSON chuẩn gồm `code`, `message`, `reqCode`, `reqTime`, `data` (`code = "0"`: tiếp nhận lệnh; `code = "CONFIG_ERROR"`: từ chối, **không** gửi sang RCS) |

> **PDA chỉ chạy Auto.** Nút Manual (chuyến lẻ chọn ô lấy → ô trả) đã bị gỡ: `POST .../fmr/manualTask` trả **HTTP 404**. PDA dùng 6 nút Auto, nút Dừng, Status và Trạng thái xe FMR (mục 6).

---

## 1. Các trường chung (áp dụng cho mọi lệnh POST)

| Trường | Kiểu dữ liệu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| `reqCode` | `string` (≤ 32 ký tự) | Có | Mã lệnh, mỗi lần bấm tạo 1 mã mới. Vision sẽ trả lại đúng mã này |
| `reqTime` | `string` | Không | Thời gian gửi lệnh, định dạng `YYYY-MM-DD hh:mm:ss` |
| `clientCode` | `string` | Không | Mã thiết bị PDA, ví dụ `PDA01` |
| `account` | `string` | Nên có | Tài khoản đăng nhập PDA (dùng để ghi log người thao tác) |

---

## 2. Tên ô trên PDA

Tên ô dùng trong Status và Trạng thái xe FMR:

| Khu vực | Danh sách ô |
| --- | --- |
| 3T | `3T_1` .. `3T_9` |
| Coil | `Coil_1` .. `Coil_5` |
| Coil Assy | `CO_1` .. `CO_7` |
| Kho WH tầng 2 | `WH_1` .. `WH_4` |

Số ô theo RCS (RCS đánh số lại từ 14/12/2026):

- **3T:** 3 hàng xếp 1→3, 4→6, 7→9 tính từ tường. `3T_1`, `3T_4`, `3T_7` là ô trong cùng (sát tường); `3T_3`, `3T_6`, `3T_9` là ô phía ngoài.
- **WH tầng 2:** 2 hàng 1–2 và 3–4. `WH_1`, `WH_3` là ô phía trong; `WH_2`, `WH_4` là ô sát cửa.
- **Coil:** xếp từ `Coil_1` đến `Coil_5`. **Coil Assy:** 2 cụm `CO_1`–`CO_3` và `CO_4`–`CO_7`.

FMR phải đứng cùng tầng với ô lấy (tầng 1 = 3T, Coil, Coil Assy; tầng 2 = WH). Nếu FMR đang ở tầng khác, Vision tự gửi lệnh đổi tầng (`QFMR`) trước rồi mới chạy chuyến Auto.

---

## 3. Nút Auto / Dừng

- **Method & URL:** `POST http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/setMode`
- **Header:** `Content-Type: application/json`
- **Request Body:**

```json
{
  "reqCode": "PDA01-20261207-0002",
  "reqTime": "2026-12-07 16:31:00",
  "clientCode": "PDA01",
  "account": "op01",
  "mode": "auto",
  "profileId": "3T_COIL"
}
```

**Dừng chế độ Auto:** gửi lại body như trên với `"mode": "manual"`.

| Nút trên PDA | `profileId` | Điểm lấy | Điểm trả |
| --- | --- | --- | --- |
| 3T → Coil | `3T_COIL` | 3T 3 → 1, 6 → 4, 9 → 7 | Coil: ô trống số nhỏ nhất (1 → 5) |
| Coil → 3T | `COIL_3T` | Coil 5 → 1 | 3T 7 → 9, 4 → 6, 1 → 3 |
| Coil Assy → WH (3 xe) | `COIL_WH_3` | Coil Assy 3 → 1 | WH 3, 4, 1, 2 |
| Coil Assy → WH (4 xe) | `COIL_WH_4` | Coil Assy 7 → 4 | WH 3, 4, 1, 2 |
| WH → Coil Assy (3 xe) | `WH_COIL_3` | WH 2, 1, 4, 3 | Coil Assy: ô trống số nhỏ nhất (1 → 3) |
| WH → Coil Assy (4 xe) | `WH_COIL_4` | WH 2, 1, 4, 3 | Coil Assy: ô trống số nhỏ nhất (4 → 7) |

Chế độ Auto sẽ lấy hết số xe đang có tại điểm lấy, thực hiện từng lệnh một theo đúng thứ tự ở bảng trên. Sau mỗi chuyến, Vision sẽ kiểm tra lại camera: nếu công nhân đưa thêm xe vào điểm lấy (kể cả ô vừa lấy) thì xe đó cũng sẽ được chở đi. Khi điểm trả đã đầy hoặc điểm lấy đã hết xe, hệ thống chờ tối đa **5 phút**; nếu có chỗ trống / có xe mới thì tiếp tục chạy, quá 5 phút Auto sẽ tự tắt (`mode` về `manual`) và người dùng phải bấm **Auto** lại.

Điểm lấy luôn lấy ô phía ngoài trước (xếp sau, lấy trước). Trả vào Coil / Coil Assy: chọn ô trống có số nhỏ nhất. Trả vào 3T / WH: theo thứ tự trong bảng, mỗi hàng trả từ ô trong cùng ra ngoài.

---

## 4. Phản hồi từ Vision (Response)

Mọi phản hồi đều tuân theo cấu trúc chuẩn sau:

```json
{
  "code": "0",
  "message": "successful",
  "reqCode": "PDA01-20261207-0001",
  "reqTime": "2026-12-07 16:30:01",
  "data": { ... }
}
```

- `code = "0"`: Vision đã tiếp nhận lệnh.
- `code = "CONFIG_ERROR"`: Vision từ chối lệnh, **không** có lệnh nào được gửi sang RCS. PDA hiển thị nội dung `message` cho người dùng.
- `message` là **câu tiếng Việt viết sẵn** cho công nhân, PDA hiện nguyên câu này. `data.reason` là mã máy (bảng dưới), dùng cho logic / ghi log; mã có đuôi thì tách theo dấu `:` rồi so phần đầu, không so nguyên chuỗi.

**Lệnh Auto được tiếp nhận:**

```json
"data": {
  "accepted": true,
  "reason": "ok",
  "mode": "auto",
  "profileId": "3T_COIL",
  "status": "auto_started:3T_COIL",
  "sources": "3T_6, 3T_5, 3T_4"
}
```

**Lệnh bị từ chối (ví dụ):**

```json
{
  "code": "CONFIG_ERROR",
  "message": "Điểm trả đã đầy, không còn ô trống",
  "data": {
    "accepted": false,
    "reason": "no_empty_destination",
    "mode": "manual",
    "profileId": "3T_COIL",
    "status": "manual_mode"
  }
}
```

### Bảng mã lỗi và thông báo hiển thị cho người dùng

| `data.reason` | Ý nghĩa (`message` tiếng Việt tương ứng) |
| --- | --- |
| `busy:task_running:<taskCode>` | FMR đang chạy lệnh khác |
| `busy:auto_running:<profileId>` | Đang chạy Auto khác, vui lòng bấm Dừng trước |
| `robot_floor_unknown:10476:...` | RCS chưa cho biết FMR đang ở tầng nào, thử lại sau / báo kỹ thuật |
| `no_source_trolley` | Điểm lấy không có xe |
| `no_empty_destination` | Điểm trả đã đầy |
| `blocked_bind_guard:settle:<ô>:...` | Ô vừa trả chưa đổi xong mã trên RCS, thử lại sau vài giây |
| `blocked_bind_guard:...` | Dữ liệu RCS lệch so với camera, vui lòng báo kỹ thuật |
| `vision_not_ready` / `camera_unknown:...` | Camera chưa sẵn sàng, vui lòng thử lại sau |
| `profileId_required` / `invalid_json_body` | Lỗi phía PDA (thiếu `profileId` hoặc JSON sai định dạng) |

---

## 5. API Status để hiển thị trạng thái

- **Method & URL:** `GET http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/status` *(gọi định kỳ mỗi 2–5 giây khi đang mở màn hình FMR)*
- **Request Body:** Không có.
- **Response:**

```json
"data": {
  "mode": "auto",
  "profileId": "3T_COIL",
  "status": "waiting_destination_empty:3T_COIL",
  "dryRun": false,
  "activeTask": {
    "taskCode": "...",
    "kind": "auto",
    "from": "3T_2",
    "to": "Coil_1",
    "taskTyp": "FMR2",
    "rcsStatus": "2"
  },
  "pendingManual": null,
  "robotFloor": "1F",
  "autoRun": {
    "profileId": "3T_COIL",
    "tasksSent": 3,
    "round": 1,
    "waitEndsAt": "2026-12-07 16:45:00"
  },
  "lastAuto": {
    "profileId": "COIL_3T",
    "finishReason": "wait_timeout:destination_full",
    "tasksSent": 4,
    "finishedAt": "..."
  },
  "lastTask": {
    "taskCode": "...",
    "from": "3T_3",
    "to": "Coil_1",
    "taskTyp": "FMR2",
    "rcsStatus": "9"
  },
  "occupied": "3T_4, 3T_5, Coil_1",
  "empty": "3T_1, 3T_2, ...",
  "unknown": ""
}
```

- `mode`: `auto` = Auto đang bật, `manual` = Auto tắt.
- `activeTask`: lệnh đang chạy (`null` = FMR đang rảnh). Ý nghĩa `rcsStatus`: `1` = đã tạo, `2` = đang chạy, `9` = hoàn thành, `5` = bị hủy. `kind = floor_switch` là lệnh đổi tầng (`from` / `to` = `1F` / `2F`, `taskTyp` = `QFMR`).
- `pendingManual`: luôn `null` (PDA không còn Manual).
- `robotFloor`: tầng FMR đang đứng theo thông tin gần nhất Vision biết (`1F` / `2F`).
- `autoRun.waitEndsAt`: chế độ Auto đang chờ; đến mốc thời gian này mà không có việc thì tự động kết thúc.
- `lastAuto.finishReason`: lý do lần chạy Auto trước kết thúc (`wait_timeout:destination_full`, `wait_timeout:source_empty`, `stopped_task_canceled:...`).
- `occupied` / `empty`: danh sách ô đang có xe / ô trống theo camera, dùng để PDA tô màu hiển thị các ô.

---

## 6. API Trạng thái xe FMR: rảnh hay đang chạy Auto, lệnh nào

- **Method & URL:** `GET http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/robotStatus`
  *(qua proxy PDA: `GET http://192.168.10.44:8090/api/robotStatus`)*. Gọi không nhanh hơn 3 giây/lần.
- **Request Body:** Không có.
- **Response** (ví dụ đang chạy Auto 3T → Coil, chuyến 3T 2 → Coil 3):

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
    "task": {
      "taskCode": "FMR23TA2COIL320261225140212",
      "kind": "auto",
      "from": "3T_2",
      "to": "Coil_3",
      "taskTyp": "FMR2",
      "rcsStatus": "2"
    },
    "robotFloor": "1F",
    "waitTimeoutSec": 300,
    "waitStartedAt": "",
    "waitEndsAt": "",
    "waitReason": "",
    "waitSecondsLeft": 0
  }
}
```

Xe rảnh, Auto tắt: `"data": {"state": "idle", "busy": false, "mode": "manual", "profileId": "", "tasksSent": 0, "task": null, "robotFloor": "1F", "waitTimeoutSec": 300, "waitStartedAt": "", "waitEndsAt": "", "waitReason": "", "waitSecondsLeft": 0}`.

| `state` | `busy` | Ý nghĩa |
| --- | --- | --- |
| `idle` | `false` | Auto tắt, xe rảnh (`task = null`) |
| `auto_running` | `true` | Auto đang bật, xe đang chạy 1 chuyến (`task` = chuyến đó) |
| `auto_checking` | `false` | Auto đang bật, xe vừa xong chuyến, Vision đang xem camera để gửi chuyến tiếp (vài giây), chưa đếm |
| `auto_waiting` | `false` | Auto đang bật, xe rảnh, không đủ điều kiện chạy: Vision **đã bắt đầu đếm 5 phút** (`waitStartedAt`) |
| `finishing` | `true` | Đã bấm Dừng (hoặc Auto đã kết thúc), xe đang làm nốt chuyến cuối |

- `profileId`: luồng Auto đang chạy; rỗng khi không có Auto nào chạy. `tasksSent`: số chuyến lần Auto này đã gửi sang RCS.
- `task`: lệnh xe đang chạy (`null` = không chạy lệnh nào). `kind = auto` là chuyến chở xe, `kind = floor_switch` là lệnh đổi tầng (`from` / `to` = `1F` / `2F`).
  `rcsStatus`: `created` = vừa tạo (chưa hỏi RCS), `1` = đã tạo, `2` = đang chạy, `9` = hoàn thành, `5` = bị hủy.
- `robotFloor`: tầng FMR đứng theo thông tin gần nhất Vision biết (`1F` / `2F`, có thể rỗng).
- `code` khác `"0"` thì **không** được hiểu là xe rảnh: hiển thị "Mất kết nối".
- **Đếm ngược 5 phút, PDA tự bấm giờ:** bắt đầu khi `state` chuyển sang `"auto_waiting"`, đếm `waitTimeoutSec` giây (300) tính **từ `waitStartedAt`** (giờ Vision bắt đầu đếm, không phải giờ PDA nhận được). `state` rời `auto_waiting` (sang `auto_running`, `auto_checking`, `finishing`, `idle`) thì dừng và xóa đồng hồ. Hết giờ Vision tự tắt Auto, PDA không cần gửi lệnh. `waitReason`: `source_empty` (điểm lấy hết xe), `destination_full` (điểm trả đầy), `camera_unknown`, `bind_guard`, `robot_floor`. Chi tiết: `docs/fmr_pda_6_nut_auto.md` mục 10.
- Bấm Dừng Auto: `lastAuto.finishReason = "stopped_by_user"`.
- App chạy trên trình duyệt (web): gọi qua proxy `http://192.168.10.44:8090/api/...` (có CORS). Vision 8023 không có CORS.
