# TouchBoost Pro

App Android (Kotlin + Jetpack Compose) — tối ưu hiệu năng khi chơi game:
chọn danh sách game trên máy, "Boost" 1 chạm để giải phóng RAM, chặn thông
báo gây giật, giữ phiên chơi ổn định. Giao diện tối, gradient tím-xanh neon,
có animation splash + nút Boost pulse + chuyển màn mượt.

## Cách build

1. Giải nén file zip.
2. Mở bằng **Android Studio** (Koala trở lên) → chọn thư mục `TouchBoostPro`.
3. Để Android Studio tự tải Gradle wrapper (file `gradle-wrapper.jar` không
   kèm theo vì môi trường tạo project này không có mạng để tải nhị phân —
   Android Studio sẽ tự sinh ra khi bạn mở project lần đầu và bấm Sync).
4. Hoặc nếu AndroidForge nhận trực tiếp mã nguồn Kotlin/Compose dạng zip,
   bạn nén nguyên thư mục `TouchBoostPro` (đã làm sẵn trong file
   `TouchBoostPro.zip` đính kèm) và tải lên.
5. `applicationId`: `com.gamerboost.touchpro` — đổi trong
   `app/build.gradle.kts` nếu cần đổi tên gói.

## Quyền app xin và vì sao (tất cả đều thật, có dùng trong code)

| Quyền | Dùng để làm gì |
|---|---|
| `QUERY_ALL_PACKAGES` | Liệt kê toàn bộ app/game đã cài để bạn chọn vào danh sách Boost |
| `KILL_BACKGROUND_PROCESSES` | Dừng tiến trình cache của app KHÔNG được chọn, giải phóng RAM |
| `ACCESS_NOTIFICATION_POLICY` | Bật "Không làm phiền" trong lúc Boost để tránh giật do thông báo |
| `WRITE_SETTINGS` | Cho phép chỉnh một số cài đặt hệ thống (độ sáng, âm thanh chạm) |
| `WAKE_LOCK` | Giữ phiên Boost chạy ổn định, không bị hệ thống ngủ giữa chừng |
| `VIBRATE` | Phản hồi rung khi bấm nút trong app |
| `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE` | Service giữ phiên Boost sống khi app chạy nền |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Không bị Android tắt Boost giữa trận để tiết kiệm pin |
| `PACKAGE_USAGE_STATS` | (cần bật thủ công trong Cài đặt) để sau này phát hiện app nào đang mở foreground |
| `POST_NOTIFICATIONS` | Hiện thông báo "đang Boost" trên Android 13+ |

## Giới hạn kỹ thuật — nói thật để không quảng cáo sai

Android **không cho bất kỳ app thường nào** (không root) thay đổi:
- Tốc độ quét cảm ứng thật (touch sampling/polling rate) — do firmware/kernel
  của chip cảm ứng kiểm soát, chỉ hãng máy mới chỉnh được qua driver.
- Hiệu năng CPU/GPU của app khác, hay "chèn" trực tiếp vào tiến trình game
  khác.

Những gì app này làm là tối ưu phần mềm **có tác dụng thật**:
- Dọn RAM cache app nền → giảm giật do thiếu bộ nhớ.
- Chặn thông báo/popup trong lúc chơi → giảm giật do vẽ lại UI.
- Giữ máy không ngủ, không bị throttle vì tối ưu pin giữa trận.
- Phản hồi rung nhanh hơn trong chính app (haptic), không áp dụng được cho
  app game khác.

Nên ghi đúng mô tả này khi đăng lên AndroidForge/Play Store để tránh bị gắn
cờ "tuyên bố sai tính năng".

## Cấu trúc

```
TouchBoostPro/
├── app/src/main/java/com/gamerboost/touchpro/
│   ├── MainActivity.kt          # điều hướng Splash -> Permission -> Home
│   ├── BoosterApp.kt
│   ├── data/                    # quét app cài sẵn + lưu lựa chọn (DataStore)
│   ├── boost/                   # logic Boost thật + Foreground Service
│   └── ui/                      # Compose: Splash, Permission, GameList, Boost
└── app/src/main/res/            # icon, màu, theme, string
```
