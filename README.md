# Weather Forecast App

![Platform](https://img.shields.io/badge/Platform-Android-brightgreen.svg?color=00ADB5&style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Java-orange.svg?style=for-the-badge)
![API](https://img.shields.io/badge/API-OpenWeatherMap-blue.svg?style=for-the-badge)
![License](https://img.shields.io/badge/License-Apache%202.0-red.svg?style=for-the-badge)

> Ung dung du bao thoi tiet Android duoc phat trien boi **Pham Le Ngoc Son**.

---

## Gioi thieu

**Weather Forecast App** la ung dung du bao thoi tiet tren nen tang Android, duoc thiet ke va phat trien boi **Pham Le Ngoc Son**. Ung dung cung cap thong tin thoi tiet chinh xac, cap nhat theo thoi gian thuc thong qua API cua OpenWeatherMap, voi giao dien dep mat va trai nghiem nguoi dung than thien.

---

## Tinh nang chinh

- **Thoi tiet hien tai**: Hien thi nhiet do, do am, ap suat khi quyen, toc do gio va mo ta tinh trang thoi tiet tai vi tri hien tai.
- **Du bao 6 ngay**: Hien thi du bao thoi tiet chi tiet cho 6 ngay tiep theo voi cac thong tin nhiet do min/max, ap suat, gio va do am.
- **Tim kiem thanh pho**: Ho tro tim kiem thoi tiet theo ten thanh pho bang cach nhap van ban hoac tim kiem bang giong noi (Voice Search).
- **Dinh vi tu dong**: Su dung GPS de tu dong xac dinh vi tri nguoi dung va hien thi thoi tiet tuong ung.
- **Lam moi du lieu**: Ho tro keo de lam moi (Swipe to Refresh) de cap nhat du lieu thoi tiet moi nhat.
- **Hieu ung Splash Screen**: Man hinh chao voi hieu ung Lottie Animation dep mat.
- **Tu dong cap nhat**: Tich hop tinh nang kiem tra va cap nhat phien ban moi cua ung dung tu Google Play.
- **Ho tro da ngon ngu**: Ho tro hien thi ten ngay trong tuan bang nhieu ngon ngu (Tieng Anh, Tieng Duc, Tieng Tay Ban Nha, Tieng Phap).
- **Giao dien toi hien dai**: Thiet ke theo phong cach Dark Theme voi tong mau teal (#00ADB5) va nen toi (#222831).

---

## Cong nghe su dung

| Thanh phan | Chi tiet |
|---|---|
| **Ngon ngu** | Java 8 |
| **Nen tang** | Android (Min SDK 19 - Android 4.4+) |
| **Target SDK** | 33 (Android 13) |
| **Build Tool** | Gradle 7.4.2 |
| **Giao dien** | Material Components, View Binding |
| **Mang** | Volley HTTP Library |
| **Vi tri** | Google Play Services Location |
| **Animation** | Lottie Animation |
| **UI Components** | Android SpinKit (Loading), SDP (Responsive Size) |
| **API** | OpenWeatherMap One Call API 3.0 |

---

## Cau truc du an

```
Weather-App/
|-- app/
|   |-- src/
|   |   |-- main/
|   |   |   |-- java/com/aniketjain/weatherapp/
|   |   |   |   |-- adapter/
|   |   |   |   |   |-- DaysAdapter.java          # Adapter cho danh sach du bao theo ngay
|   |   |   |   |-- location/
|   |   |   |   |   |-- CityFinder.java            # Xac dinh ten thanh pho tu toa do GPS
|   |   |   |   |   |-- LocationCord.java          # Luu tru toa do va API key
|   |   |   |   |-- network/
|   |   |   |   |   |-- InternetConnectivity.java  # Kiem tra ket noi mang
|   |   |   |   |-- toast/
|   |   |   |   |   |-- Toaster.java               # Hien thi thong bao tuy chinh
|   |   |   |   |-- update/
|   |   |   |   |   |-- UpdateUI.java              # Cap nhat giao dien va dich ngon ngu
|   |   |   |   |-- url/
|   |   |   |   |   |-- URL.java                   # Xay dung URL goi API
|   |   |   |   |-- HomeActivity.java              # Man hinh chinh hien thi thoi tiet
|   |   |   |   |-- SplashScreen.java              # Man hinh chao ung dung
|   |   |   |-- res/
|   |   |   |   |-- layout/                        # Cac file giao dien XML
|   |   |   |   |-- drawable/                      # Hinh anh va icon thoi tiet
|   |   |   |   |-- values/                        # Chuoi, mau sac, kieu dang
|   |   |   |   |-- values-de/                     # Ho tro tieng Duc
|   |   |   |   |-- values-es/                     # Ho tro tieng Tay Ban Nha
|   |   |   |   |-- values-fr/                     # Ho tro tieng Phap
|   |   |   |-- AndroidManifest.xml
|   |-- build.gradle                               # Cau hinh build ung dung
|-- build.gradle                                   # Cau hinh build project
|-- settings.gradle                                # Cai dat project
|-- LICENSE                                        # Giay phep Apache 2.0
|-- README.md                                      # Tai lieu du an
```

---

## Yeu cau he thong

- **Android**: Phien ban 4.4 (KitKat, API 19) tro len
- **RAM**: Toi thieu 1GB
- **Bo nho**: Toi thieu 20MB dung luong trong
- **Ket noi mang**: Can ket noi Internet (WiFi hoac 4G/5G) de tai du lieu thoi tiet
- **Quyen truy cap**: Vi tri (GPS), Internet

---

## Huong dan cai dat va su dung

### Buoc 1: Clone du an

```bash
git clone https://github.com/sonpln/Weather-App.git
```

### Buoc 2: Tao API Key

1. Truy cap trang web [OpenWeatherMap](https://openweathermap.org/).
2. Dang ky tai khoan mien phi.
3. Vao muc **API Keys** de tao mot API Key moi.
4. Dang ky su dung [One Call API 3.0](https://openweathermap.org/api/one-call-3).

### Buoc 3: Cau hinh API Key

Mo file `app/src/main/java/com/aniketjain/weatherapp/location/LocationCord.java` va thay the API Key:

```java
public final static String API_KEY = "YOUR_API_KEY_HERE";
```

### Buoc 4: Build va chay ung dung

1. Mo du an bang **Android Studio** (phien ban Arctic Fox tro len).
2. Doi Gradle dong bo xong.
3. Ket noi thiet bi Android hoac su dung Android Emulator.
4. Nhan **Run** (Shift + F10) de build va cai dat ung dung.

---

## API duoc su dung

### OpenWeatherMap One Call API 3.0

- **URL goc**: `https://api.openweathermap.org/data/2.5/onecall`
- **Tham so**:
  - `lat`, `lon`: Toa do vi tri
  - `appid`: API Key
  - `exclude`: Loai tru du lieu khong can (vd: `minutely`)

### Du lieu API cung cap

| Du lieu | Mo ta |
|---|---|
| Current Weather | Thoi tiet hien tai (nhiet do, do am, ap suat, gio) |
| Daily Forecast | Du bao theo ngay (toi da 8 ngay) |
| Hourly Forecast | Du bao theo gio (toi da 48 gio) |
| Weather Alerts | Canh bao thoi tiet quoc gia |

---

## Quyen truy cap (Permissions)

| Quyen | Muc dich |
|---|---|
| `INTERNET` | Ket noi mang de tai du lieu thoi tiet |
| `ACCESS_NETWORK_STATE` | Kiem tra trang thai ket noi mang |
| `ACCESS_FINE_LOCATION` | Xac dinh vi tri chinh xac bang GPS |
| `ACCESS_COARSE_LOCATION` | Xac dinh vi tri gan dung bang mang |

---

## Thu vien phu thuoc (Dependencies)

| Thu vien | Phien ban | Muc dich |
|---|---|---|
| AndroidX AppCompat | 1.6.1 | Tuong thich nguoc giao dien |
| Material Components | 1.9.0 | Thanh phan giao dien Material Design |
| ConstraintLayout | 2.1.4 | Bo cuc giao dien linh hoat |
| Volley | 1.2.1 | Goi HTTP request lay du lieu JSON |
| Play Services Location | 21.0.1 | Dich vu vi tri GPS |
| Lottie | 5.2.0 | Hieu ung animation cho Splash Screen |
| Android SpinKit | 1.4.0 | Hieu ung loading tuy chinh |
| SwipeRefreshLayout | 1.1.0 | Keo de lam moi du lieu |
| SDP | 1.1.0 | Kich thuoc responsive cho nhieu man hinh |
| Play Core | 1.10.3 | Tu dong cap nhat ung dung |
| MultiDex | 2.0.1 | Ho tro nhieu file DEX |

---

## Thiet ke giao dien

- **Theme**: Dark Mode
- **Mau nen chinh**: `#222831`
- **Mau chu**: `#EEEEEE`
- **Mau nhan (Accent)**: `#00ADB5` (Teal)
- **Font chu**: KoHo Regular
- **Huong man hinh**: Chi ho tro doc (Portrait)
- **Responsive**: Su dung thu vien SDP de tuong thich nhieu kich thuoc man hinh

---

## Phien ban

| Phien ban | Ma phien ban | Ghi chu |
|---|---|---|
| 1.0.5 | 5 | Phien ban hien tai |

---

## Tac gia

**Pham Le Ngoc Son**

- Du an nay duoc thiet ke, phat trien va bao tri boi Pham Le Ngoc Son.
- Moi thac mac hoac dong gop, vui long lien he qua GitHub.

---

## Giay phep

```
Copyright 2024 Pham Le Ngoc Son

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
