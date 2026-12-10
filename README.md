# 📡 RF Frequency ↔ Band/Channel Calculator

**Link**: http://freqcal.kro.kr/

A simple, web-based calculator for converting between RF frequency (MHz) and band/channel numbers, focused on Bluetooth (BT) and Wifi.

---

## ✨ Features

- 🔄 **Frequency → Band/Channel:**  
  Enter one or more frequencies (comma-separated) in MHz to get the corresponding band and channel.
- 🔄 **Band/Channel → Frequency:**  
  Enter a band and one or more channels (comma-separated) to get the corresponding frequency in MHz.
- 📶 Supports Bluetooth (BT) and Wifi.
- ✅ Multiple value support with clean, line-by-line output.

---

## 🚀 Usage

1. **Open** `index.html` in your web browser.
2. Use the **first section** to convert from frequency to band/channel.
3. Use the **second section** to convert from band/channel to frequency.

---

## 💡 Result & Notification Messages

When you enter values and click the **Calculate** button, the calculator will display messages such as:

- ✅ **Calculation Result:**  
  Shows the calculated band/channel or frequency based on your input.
- ⚠️ **Invalid Input:**  
  If you enter an invalid frequency, band, or channel, a message will appear indicating the input is out of range or not supported.
- ℹ️ **Missing Input:**  
  If required fields are empty, a message will prompt you to enter the necessary values.

These messages help guide you to enter correct values and understand the calculation results.

---

## 📋 Supported Bands & Channels

### Bluetooth (BT)

| Standard | Band | Channel Range | Frequency Range (MHz) |
| -------- | ---- | ------------- | --------------------- |
| DH5      | 0    | 0 ~ 78        | 2402 ~ 2480           |
| BLE      | 0    | 0 ~ 39        | 2402 ~ 2480           |
| DH5      | 1    | 0 ~ 100       | 5150 ~ 5250           |
| BLE      | 1    | 0 ~ 50        | 5150 ~ 5250           |
| DH5      | 2    | 0 ~ 125       | 5725 ~ 5850           |
| BLE      | 2    | 0 ~ 62        | 5725 ~ 5850           |
| DH5      | 4    | 0 ~ 125       | 5925 ~ 6050           |
| BLE      | 4    | 0 ~ 62        | 5925 ~ 6050           |
| DH5      | 5    | 0 ~ 124       | 6051 ~ 6175           |
| BLE      | 5    | 0 ~ 62        | 6051 ~ 6175           |
| DH5      | 6    | 0 ~ 124       | 6176 ~ 6300           |
| BLE      | 6    | 0 ~ 62        | 6176 ~ 6300           |
| DH5      | 7    | 0 ~ 124       | 6301 ~ 6425           |
| BLE      | 7    | 0 ~ 62        | 6301 ~ 6425           |

### WiFi

| Band    | Channel Range | Frequency Range (MHz) |
| ------- | ------------- | --------------------- |
| 2.4 GHz | 1 ~ 15        | 2412 ~ 2484           |
| 5 GHz   | 0 ~ 180       | 5000 ~ 5900           |
| 6 GHz   | 0 ~ 220       | 5950 ~ 7050           |

> Table info may differ by implementation or standard.

---

## 🗂️ Project Structure

```
index.html      # 메인 페이지 (v1.0.0, CSS·JS 포함 단일 파일)
privacy.html    # 개인정보처리방침 (Google Play 개인정보처리방침 URL)
CNAME           # 커스텀 도메인 freqcal.kro.kr (GitHub Pages)
robots.txt      # 크롤러 허용 + sitemap 위치
sitemap.xml     # 색인용 URL 목록
ads.txt         # Google AdSense 승인 판매자 선언 (pub-1664575217953261)
img/            # README 스크린샷 이미지

# v0.x 레거시 (2026-12-10 개편 이후 index.html에서 더 이상 참조하지 않음.
# 기존에 공유된 링크가 깨지지 않도록 삭제하지 않고 그대로 둡니다.)
style.css       # 구 버전 스타일
script.js       # 구 버전 계산 로직 (version.json을 fetch해 푸터에 버전 표시)
version.json    # 구 버전 번호 표시용 (0.1.2)
```

> 2026-12-10: 밝은 디자인 v1.0.0을 `master` 브랜치에 배포했습니다.
>
> 2026-12-11: AdSense 게시자 ID `ca-pub-1664575217953261`을 반영했습니다. `<head>`의 `google-adsense-account` 메타와
> `adsbygoogle.js` 로더를 활성화하고 사이트 루트에 `ads.txt`를 추가했습니다. 개별 광고 단위(`data-ad-slot`) ID는
> 아직 없어서 본문 슬롯 2곳·하단 배너는 점선 placeholder로 두고, `<ins>` 코드만 `data-ad-client`를 채워 주석으로
> 준비해 두었습니다. 단위 ID를 발급받으면 해당 주석을 풀고 `여기에_광고단위_ID`만 바꾸면 됩니다.

---

## 📝 Example

- **Frequency → Band/Channel (Single):**  
  Enter `2441` MHz (Bluetooth, DH5) → Band: `0`, Channel: `39`

- **Frequency → Band/Channel (Multiple):**  
  Enter `2440, 2480, 5150` MHz (Bluetooth, DH5) →
  ```
  2440MHz → Band: 0, Ch: 19
  2480MHz → Band: 0, Ch: 39
  5150MHz → Band: 1, Ch: 0
  ```

- **Band/Channel → Frequency (Multiple):**  
  Enter Band: `0`, Channels: `0,19,39` (Bluetooth, DH5) → 
  ```
  Frequency: 2402, 2440, 2480 MHz
  ```

- Invalid value
  ![invalidvalue](./img/invalid_freq.png)
- Empty value
  ![emptyvalue](./img/empty_freq.png)
