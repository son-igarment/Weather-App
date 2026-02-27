# Ứng Dụng Dự Báo Thời Tiết

![Platform](https://img.shields.io/badge/Nền_tảng-Android-brightgreen.svg?color=00ADB5&style=for-the-badge)
![Language](https://img.shields.io/badge/Ngôn_ngữ-Java-orange.svg?style=for-the-badge)
![API](https://img.shields.io/badge/API-OpenWeatherMap-blue.svg?style=for-the-badge)
![License](https://img.shields.io/badge/Giấy_phép-Apache%202.0-red.svg?style=for-the-badge)

> Ứng dụng dự báo thời tiết Android được phát triển bởi **Phạm Lê Ngọc Sơn**.

---

## Giới thiệu

**Ứng Dụng Dự Báo Thời Tiết** là ứng dụng dự báo thời tiết trên nền tảng Android, được thiết kế và phát triển bởi **Phạm Lê Ngọc Sơn**. Ứng dụng cung cấp thông tin thời tiết chính xác, cập nhật theo thời gian thực thông qua API của OpenWeatherMap, với giao diện đẹp mắt và trải nghiệm người dùng thân thiện.

---

## Tính năng chính

- **Thời tiết hiện tại**: Hiển thị nhiệt độ, độ ẩm, áp suất khí quyển, tốc độ gió và mô tả tình trạng thời tiết tại vị trí hiện tại.
- **Dự báo 6 ngày**: Hiển thị dự báo thời tiết chi tiết cho 6 ngày tiếp theo với các thông tin nhiệt độ thấp nhất/cao nhất, áp suất, gió và độ ẩm.
- **Tìm kiếm thành phố**: Hỗ trợ tìm kiếm thời tiết theo tên thành phố bằng cách nhập văn bản hoặc tìm kiếm bằng giọng nói (Voice Search).
- **Định vị tự động**: Sử dụng GPS để tự động xác định vị trí người dùng và hiển thị thời tiết tương ứng.
- **Làm mới dữ liệu**: Hỗ trợ kéo để làm mới (Swipe to Refresh) để cập nhật dữ liệu thời tiết mới nhất.
- **Hiệu ứng Màn hình chào**: Màn hình chào với hiệu ứng Lottie Animation đẹp mắt.
- **Tự động cập nhật**: Tích hợp tính năng kiểm tra và cập nhật phiên bản mới của ứng dụng từ Google Play.
- **Hỗ trợ đa ngôn ngữ**: Hỗ trợ hiển thị tên ngày trong tuần bằng nhiều ngôn ngữ (Tiếng Anh, Tiếng Đức, Tiếng Tây Ban Nha, Tiếng Pháp).
- **Giao diện tối hiện đại**: Thiết kế theo phong cách Dark Theme với tông màu teal (#00ADB5) và nền tối (#222831).

---

## Công nghệ sử dụng

| Thành phần | Chi tiết |
|---|---|
| **Ngôn ngữ** | Java 8 |
| **Nền tảng** | Android (Min SDK 19 - Android 4.4+) |
| **Target SDK** | 33 (Android 13) |
| **Công cụ Build** | Gradle 7.4.2 |
| **Giao diện** | Material Components, View Binding |
| **Mạng** | Thư viện Volley HTTP |
| **Vị trí** | Google Play Services Location |
| **Hoạt ảnh** | Lottie Animation |
| **Thành phần giao diện** | Android SpinKit (Hiệu ứng tải), SDP (Kích thước tương thích) |
| **API** | OpenWeatherMap One Call API 3.0 |

---

## Cấu trúc dự án

```
Weather-App/
|-- app/
|   |-- src/
|   |   |-- main/
|   |   |   |-- java/com/aniketjain/weatherapp/
|   |   |   |   |-- adapter/
|   |   |   |   |   |-- DaysAdapter.java          # Bộ điều hợp cho danh sách dự báo theo ngày
|   |   |   |   |-- location/
|   |   |   |   |   |-- CityFinder.java            # Xác định tên thành phố từ tọa độ GPS
|   |   |   |   |   |-- LocationCord.java          # Lưu trữ tọa độ và khóa API
|   |   |   |   |-- network/
|   |   |   |   |   |-- InternetConnectivity.java  # Kiểm tra kết nối mạng
|   |   |   |   |-- toast/
|   |   |   |   |   |-- Toaster.java               # Hiển thị thông báo tùy chỉnh
|   |   |   |   |-- update/
|   |   |   |   |   |-- UpdateUI.java              # Cập nhật giao diện và dịch ngôn ngữ
|   |   |   |   |-- url/
|   |   |   |   |   |-- URL.java                   # Xây dựng URL gọi API
|   |   |   |   |-- HomeActivity.java              # Màn hình chính hiển thị thời tiết
|   |   |   |   |-- SplashScreen.java              # Màn hình chào ứng dụng
|   |   |   |-- res/
|   |   |   |   |-- layout/                        # Các tệp giao diện XML
|   |   |   |   |-- drawable/                      # Hình ảnh và biểu tượng thời tiết
|   |   |   |   |-- values/                        # Chuỗi, màu sắc, kiểu dáng
|   |   |   |   |-- values-de/                     # Hỗ trợ Tiếng Đức
|   |   |   |   |-- values-es/                     # Hỗ trợ Tiếng Tây Ban Nha
|   |   |   |   |-- values-fr/                     # Hỗ trợ Tiếng Pháp
|   |   |   |-- AndroidManifest.xml
|   |-- build.gradle                               # Cấu hình build ứng dụng
|-- build.gradle                                   # Cấu hình build dự án
|-- settings.gradle                                # Cài đặt dự án
|-- LICENSE                                        # Giấy phép Apache 2.0
|-- README.md                                      # Tài liệu dự án
```

---

## Yêu cầu hệ thống

- **Android**: Phiên bản 4.4 (KitKat, API 19) trở lên
- **RAM**: Tối thiểu 1GB
- **Bộ nhớ**: Tối thiểu 20MB dung lượng trống
- **Kết nối mạng**: Cần kết nối Internet (WiFi hoặc 4G/5G) để tải dữ liệu thời tiết
- **Quyền truy cập**: Vị trí (GPS), Internet

---

## Hướng dẫn cài đặt và sử dụng

### Bước 1: Clone dự án

```bash
git clone https://github.com/sonpln/Weather-App.git
```

### Bước 2: Tạo khóa API

1. Truy cập trang web [OpenWeatherMap](https://openweathermap.org/).
2. Đăng ký tài khoản miễn phí.
3. Vào mục **API Keys** để tạo một khóa API mới.
4. Đăng ký sử dụng [One Call API 3.0](https://openweathermap.org/api/one-call-3).

### Bước 3: Cấu hình khóa API

Mở tệp `app/src/main/java/com/aniketjain/weatherapp/location/LocationCord.java` và thay thế khóa API:

```java
public final static String API_KEY = "KHÓA_API_CỦA_BẠN";
```

### Bước 4: Build và chạy ứng dụng

1. Mở dự án bằng **Android Studio** (phiên bản Arctic Fox trở lên).
2. Đợi Gradle đồng bộ xong.
3. Kết nối thiết bị Android hoặc sử dụng Android Emulator.
4. Nhấn **Run** (Shift + F10) để build và cài đặt ứng dụng.

---

## API được sử dụng

### OpenWeatherMap One Call API 3.0

- **URL gốc**: `https://api.openweathermap.org/data/2.5/onecall`
- **Tham số**:
  - `lat`, `lon`: Tọa độ vị trí
  - `appid`: Khóa API
  - `exclude`: Loại trừ dữ liệu không cần (ví dụ: `minutely`)

### Dữ liệu API cung cấp

| Dữ liệu | Mô tả |
|---|---|
| Thời tiết hiện tại | Nhiệt độ, độ ẩm, áp suất, gió tại thời điểm hiện tại |
| Dự báo theo ngày | Dự báo thời tiết theo ngày (tối đa 8 ngày) |
| Dự báo theo giờ | Dự báo thời tiết theo giờ (tối đa 48 giờ) |
| Cảnh báo thời tiết | Cảnh báo thời tiết cấp quốc gia |

---

## Quyền truy cập

| Quyền | Mục đích |
|---|---|
| `INTERNET` | Kết nối mạng để tải dữ liệu thời tiết |
| `ACCESS_NETWORK_STATE` | Kiểm tra trạng thái kết nối mạng |
| `ACCESS_FINE_LOCATION` | Xác định vị trí chính xác bằng GPS |
| `ACCESS_COARSE_LOCATION` | Xác định vị trí gần đúng bằng mạng |

---

## Thư viện phụ thuộc

| Thư viện | Phiên bản | Mục đích |
|---|---|---|
| AndroidX AppCompat | 1.6.1 | Tương thích ngược giao diện |
| Material Components | 1.9.0 | Thành phần giao diện Material Design |
| ConstraintLayout | 2.1.4 | Bố cục giao diện linh hoạt |
| Volley | 1.2.1 | Gửi yêu cầu HTTP lấy dữ liệu JSON |
| Play Services Location | 21.0.1 | Dịch vụ vị trí GPS |
| Lottie | 5.2.0 | Hiệu ứng hoạt ảnh cho Màn hình chào |
| Android SpinKit | 1.4.0 | Hiệu ứng tải tùy chỉnh |
| SwipeRefreshLayout | 1.1.0 | Kéo để làm mới dữ liệu |
| SDP | 1.1.0 | Kích thước tương thích cho nhiều màn hình |
| Play Core | 1.10.3 | Tự động cập nhật ứng dụng |
| MultiDex | 2.0.1 | Hỗ trợ nhiều tệp DEX |

---

## Thiết kế giao diện

- **Chủ đề**: Chế độ tối (Dark Mode)
- **Màu nền chính**: `#222831`
- **Màu chữ**: `#EEEEEE`
- **Màu nhấn**: `#00ADB5` (Teal)
- **Phông chữ**: KoHo Regular
- **Hướng màn hình**: Chỉ hỗ trợ dọc (Portrait)
- **Tương thích**: Sử dụng thư viện SDP để tương thích nhiều kích thước màn hình

---

## Phiên bản

| Phiên bản | Mã phiên bản | Ghi chú |
|---|---|---|
| 1.0.5 | 5 | Phiên bản hiện tại |

---

## Tác giả

**Phạm Lê Ngọc Sơn**

- Dự án này được thiết kế, phát triển và bảo trì bởi Phạm Lê Ngọc Sơn.
- Mọi thắc mắc hoặc đóng góp, vui lòng liên hệ qua GitHub.

---

## Giấy phép

```
Bản quyền 2024 Phạm Lê Ngọc Sơn

Được cấp phép theo Giấy phép Apache, Phiên bản 2.0 ("Giấy phép");
bạn không được sử dụng tệp này trừ khi tuân thủ Giấy phép.
Bạn có thể lấy bản sao Giấy phép tại

    http://www.apache.org/licenses/LICENSE-2.0

Trừ khi được yêu cầu bởi luật hiện hành hoặc được đồng ý bằng văn bản,
phần mềm được phân phối theo Giấy phép được phân phối trên CƠ SỞ "NGUYÊN TRẠNG",
KHÔNG CÓ BẢO ĐẢM HOẶC ĐIỀU KIỆN DƯỚI BẤT KỲ HÌNH THỨC NÀO, dù rõ ràng hay ngụ ý.
Xem Giấy phép để biết các quyền và giới hạn cụ thể theo Giấy phép.
```
