# API PDA gửi cho Vision để gửi lệnh lên RCS

## Tổng quan kết nối (URL – Method – Header – Request Body – Response)

| Mục | Thông số |
| --- | --- |
| **URL** | • **Manual:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/manualTask`<br>• **Auto / Dừng:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/setMode`<br>• **Status:** `http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/status` |
| **Method** | `POST` (cho Manual và Auto / Dừng); `GET` (cho Status) |
| **Header** | `Content-Type: application/json` *(Địa chỉ IP của PDA phải được thêm vào allowlist `configs/auto_dispatch.json` của Vision, nếu không sẽ nhận lỗi **HTTP 403**)* |
| **Request Body** | Dữ liệu JSON, tên trường viết theo kiểu `lowerCamel` (tương tự RCS-2000), gồm các trường chung + trường riêng của từng lệnh (`GET /status` không có body) |
| **Response** | JSON chuẩn gồm `code`, `message`, `reqCode`, `reqTime`, `data` (`code = "0"`: tiếp nhận lệnh; `code = "CONFIG_ERROR"`: từ chối, **không** gửi sang RCS) |

---

## 1. Các trường chung (áp dụng cho mọi lệnh POST)

| Trường | Kiểu dữ liệu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| `reqCode` | `string` (≤ 32 ký tự) | Có | Mã lệnh, mỗi lần bấm tạo 1 mã mới. Vision sẽ trả lại đúng mã này |
| `reqTime` | `string` | Không | Thời gian gửi lệnh, định dạng `YYYY-MM-DD hh:mm:ss` |
| `clientCode` | `string` | Không | Mã thiết bị PDA, ví dụ `PDA01` |
| `account` | `string` | Nên có | Tài khoản đăng nhập PDA (dùng để ghi log người thao tác) |

---

## 2. Nút Manual: Chọn ô lấy → ô trả

- **Method & URL:** `POST http://192.168.10.44:8023/service/rest/visionAutoDispatch/fmr/manualTask`
- **Header:** `Content-Type: application/json`
- **Request Body:**

```json
{
  "reqCode": "PDA01-20261207-0001",
  "reqTime": "2026-12-07 16:30:00",
  "clientCode": "PDA01",
  "account": "op01",
  "from": "Coil_1",
  "to": "3T_3"
}
```

`from` / `to` là mã số ô hiển thị trên PDA:

| Khu vực | Danh sách ô |
| --- | --- |
| 3T | `3T_1` .. `3T_9` |
| Coil | `Coil_1` .. `Coil_5` |
| Coil Assy | `CO_1` .. `CO_7` |
| Kho WH tầng 2 | `WH_1` .. `WH_4` |

Vision tự kiểm tra ô lấy có xe, ô trả còn trống, đúng thứ tự lấy/trả trong làn, sau đó tự chọn template RCS và gửi lệnh. **Không hỗ trợ tuyến 3T ↔ WH.**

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
| 3T → Coil | `3T_COIL` | 3T 1 → 9 | Coil 1 → 5 |
| Coil → 3T | `COIL_3T` | Coil 1 → 5 | 3T 9 → 1 |
| Coil Assy → WH (3 xe) | `COIL_WH_3` | Coil Assy 1 → 3 | WH 2, 1, 4, 3 |
| Coil Assy → WH (4 xe) | `COIL_WH_4` | Coil Assy 4 → 7 | WH 2, 1, 4, 3 |
| WH → Coil Assy (3 xe) | `WH_COIL_3` | WH 1 → 4 | Coil Assy 1 → 3 |
| WH → Coil Assy (4 xe) | `WH_COIL_4` | WH 1 → 4 | Coil Assy 4 → 7 |

Chế độ Auto sẽ lấy hết số xe đang có tại điểm lấy, thực hiện từng lệnh một theo đúng thứ tự ở bảng trên. Sau mỗi chuyến, Vision sẽ kiểm tra lại camera: nếu công nhân đưa thêm xe vào điểm lấy (kể cả ô vừa lấy) thì xe đó cũng sẽ được chở đi. Khi điểm trả đã đầy hoặc điểm lấy đã hết xe, hệ thống chờ tối đa **10 phút**; nếu có chỗ trống / có xe mới thì tiếp tục chạy, quá 10 phút sẽ tự động chuyển về chế độ **Manual** và người dùng phải bấm **Auto** lại.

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

**Lệnh Manual được tiếp nhận:**

```json
"data": {
  "accepted": true,
  "reason": "ok",
  "taskCode": "FMRMCOILFF103TA120261207163000",
  "taskTyp": "F14RT",
  "from": "Coil_1",
  "to": "3T_3",
  "path": ["Coil_1", "55${06}"],
  "status": "task_created:FMRMCOILFF103TA120261207163000"
}
```

**Lệnh Auto được tiếp nhận:**

```json
"data": {
  "accepted": true,
  "reason": "ok",
  "mode": "auto",
  "profileId": "3T_COIL",
  "status": "auto_started:3T_COIL",
  "sources": "3T_4, 3T_5, 3T_6"
}
```

**Lệnh bị từ chối (ví dụ):**

```json
{
  "code": "CONFIG_ERROR",
  "message": "dest:3T_1:fill_inner_first:3T_3",
  "data": {
    "accepted": false,
    "reason": "dest:3T_1:fill_inner_first:3T_3",
    "status": "manual_mode"
  }
}
```

### Bảng mã lỗi và thông báo hiển thị cho người dùng

| `message` | Thông báo hiển thị cho người dùng |
| --- | --- |
| `source:<ô>:empty` | Ô lấy không có xe |
| `source:<ô>:take_front_first:<ô2>` | Phải lấy ô `<ô2>` (phía ngoài) trước |
| `dest:<ô>:occupied` | Ô trả đang có xe |
| `dest:<ô>:fill_inner_first:<ô2>` | Phải trả vào ô `<ô2>` (phía trong) trước |
| `busy:task_running:<taskCode>` | FMR đang chạy lệnh khác |
| `busy:auto_running:<profileId>` | Đang chạy Auto, vui lòng bấm Manual trước |
| `no_source_trolley` | Điểm lấy không có xe |
| `no_empty_destination` | Điểm trả đã đầy |
| `unknown_position` | Sai tên ô |
| `no_template:lane>lane:cross` | Không hỗ trợ tuyến 3T ↔ WH |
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
    "from": "3T_1",
    "to": "Coil_1",
    "taskTyp": "FMR2",
    "rcsStatus": "9"
  },
  "occupied": "3T_4, 3T_5, Coil_1",
  "empty": "3T_1, 3T_2, ...",
  "unknown": ""
}
```

- `mode`: nút chế độ nào đang bật (`manual` / `auto`).
- `activeTask`: lệnh đang chạy (`null` = FMR đang rảnh). Ý nghĩa `rcsStatus`: `1` = đã tạo, `2` = đang chạy, `9` = hoàn thành, `5` = bị hủy.
- `autoRun.waitEndsAt`: chế độ Auto đang chờ; đến mốc thời gian này mà không có việc thì tự động kết thúc.
- `lastAuto.finishReason`: lý do lần chạy Auto trước kết thúc (`wait_timeout:destination_full`, `wait_timeout:source_empty`, `stopped_task_canceled:...`).
- `occupied` / `empty`: danh sách ô đang có xe / ô trống theo camera, dùng để PDA tô màu hiển thị các ô.
