# Design Dev Kit Board ESP32-P4
## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Kiến trúc phần cứng](#2-kiến-trúc-phần-cứng)
3. [Sơ đồ mạch nguyên lý](#3-sơ-đồ-mạch-nguyên-lý)
4. [Lựa chọn linh kiện](#4-lựa-chọn-linh-kiện)
5. [Layout](#5-layout)
6. [Tài liệu tham khảo](#6-tài-liệu-tham-khảo)

---

## 1. Tổng quan

Đây là Board phát triển (dev kit) cho vi điều khiển **ESP32-P4**, tích hợp ESP32-C6 cho kết nối không dây, Ethernet, USB, MicroSD, cổng màn hình MIPI-DSI và camera MIPI-CSI, cùng header IO 2×20.

**Số lớp:** 4 lớp, trong đó:

- Lớp 1 (F.Cu – Top): linh kiện chính + đi dây tín hiệu, phủ đồng GND
- Lớp 2 (In1.Cu): mặt phẳng **GND** liền
- Lớp 3 (In2.Cu): mặt phẳng nguồn **3V3** (ESP_3V3), có một số dây nguồn/tín hiệu
- Lớp 4 (B.Cu – Bottom): linh kiện phụ (tụ decoupling, nguồn VDD_HP, diode…) + dây tín hiệu, phủ đồng GND

**Ảnh minh họa:**

| Ảnh 3D mặt trên | Ảnh 3D mặt dưới |
|:---:|:---:|
| ![Ảnh 3D mặt trên](Images/3d_top.png) | ![Ảnh 3D mặt dưới](Images/3d_bottom.png) |

![Ảnh 3D góc nghiêng](Images/3d_iso.png)

*Ảnh chụp từ 3D Viewer của KiCad.*

![Ảnh layout](Images/layout.png)

**Bảng thông số chính:**

| Thông số | Giá trị |
|---|---|
| Điện áp vào | 5 V qua 3 cổng USB-C (OR bằng diode SS14), công tắc nguồn SW101 |
| Nguồn trên board | 3.3 V (AP63203), VDD_HP ≈ 1.2 V cho lõi P4 (AP63200) |
| Giao tiếp hỗ trợ | Wi-Fi/BLE (ESP32-C6 qua SDIO), Ethernet 10/100 (RMII, RJ45), 3 × USB-C (Serial/JTAG, USB 1.1 OTG, USB 2.0 HS), 1 × USB-A host, MicroSD, MIPI-DSI, MIPI-CSI, I2C, UART, GPIO |
| Kích thước | 106.35 × 116.88 mm |
| Số lớp | 4 |

---

## 2. Kiến trúc phần cứng

**Sơ đồ khối:**

![Sơ đồ khối](Images/block_diagram.png)

**Sơ lược từng khối và chức năng:**

- **POWER:** 3 cổng USB-C → SS14 → USB_5V → SW101 → VCC_5V; AP63203 hạ 5 V → 3.3 V; AP63200 hạ 3.3 V → VDD_HP (P4 điều khiển EN/FB). LED báo 5 V và 3.3 V.
- **ESP32-P4:** MCU chính, Flash ngoài W25Q64 (8 MB), thạch anh 40 MHz và 32.768 kHz.
- **Wireless interface:** module ESP32-C6-MINI-1 nối với P4 qua SDIO 4-bit; header 2×3 (J301) để nạp/debug UART cho C6; LED trên GPIO14 của C6.
- **MicroSD Card:** khe MicroSD giao tiếp SD 4-bit, nguồn thẻ bật/tắt bằng MOSFET AO3401A (GPIO45).
- **Boot & Reset:** nút RESET (CHIP_PU) và BOOT (GPIO35).
- **Header IO:** header 2×20 đưa GPIO, I2C, 3V3, 5V, GND ra ngoài.
- **DIS & CAM:** 2 đầu FPC 15 pin cho màn hình MIPI-DSI (2 lane) và camera MIPI-CSI (2 lane), kèm I2C.
- **Ethernet:** PHY IP101GRI (RMII, thạch anh 25 MHz) → RJ45 HR911105A có magnetics.
- **USB:** USB_0 (USB Serial/JTAG), USB_1 (USB 1.1 OTG), USB_2 (USB 2.0 OTG High-Speed), USB-A host dùng chung đường HS với công tắc nguồn TPS2051; chống ESD bằng USBLC6-2SC6.

---

## 3. Sơ đồ mạch nguyên lý

Chi tiết xem thư mục [`Schematic`](Schematic/).

- **File sơ đồ nguyên lý (PDF):** [`ESP32_P4_schematic.pdf`](Schematic/ESP32_P4_schematic.pdf)
- **Pinout header IO 2×20 (J401):**

| Chân | Tín hiệu | Chân | Tín hiệu |
|---|---|---|---|
| 1 | 3V3 | 2 | GPIO45 |
| 3 | I2C_SDA | 4 | 5V |
| 5 | I2C_SCL | 6 | GND |
| 7 | GPIO23 | 8 | GPIO37 |
| 9 | GND | 10 | GPIO38 |
| 11 | GPIO21 | 12 | GPIO22 |
| 13 | GPIO20 | 14 | GND |
| 15 | GPIO6 | 16 | GPIO5 |
| 17 | 3V3 | 18 | GPIO4 |
| 19 | GPIO3 | 20 | GND |
| 21 | GPIO2 | 22 | GPIO1 |
| 23 | GPIO0 | 24 | GPIO36 |
| 25 | GND | 26 | GPIO32 |
| 27 | NC | 28 | NC |
| 29 | GPIO33 | 30 | GND |
| 31 | 3V3 | 32 | GPIO54 |
| 33 | GPIO48 | 34 | GND |
| 35 | GPIO53 | 36 | GPIO46 |
| 37 | GPIO47 | 38 | 5V |
| 39 | GND | 40 | 5V |

---

## 4. Lựa chọn linh kiện

Xem chi tiết tại: [`BOMLIST ESP32-P4`](https://docs.google.com/spreadsheets/d/1KXqtxtyfIfGFyNQWCxPUT9MgocRsEeu8Nj9aQbwjR44/edit?usp=sharing)

**Bảng tóm tắt linh kiện chính:**

| Chức năng | Linh kiện (mã) |
|---|---|
| Vi điều khiển | ESP32-P4 |
| Không dây | ESP32-C6-MINI-1 |
| Flash | W25Q64FVSSIG |
| Buck 3.3 V | AP63203WU |
| Buck VDD_HP | AP63200WU |
| Ethernet PHY | IP101GRI |
| Bảo vệ USB | USBLC6-2SC6 |
| Công tắc nguồn USB-A | TPS2051CDBVR |
| OR nguồn | SS14 |

---

## 5. Layout

Chi tiết xem thư mục [`Layout`](Layout/) (file [`ESP32_P4_layout.pdf`](Layout/ESP32_P4_layout.pdf) gồm từng lớp đồng và silkscreen).

- **Kích thước:** 106.35 × 116.88 mm
- **Số lớp:** 4

![4 lớp đồng](Images/layers.png)

**Bảng rule:**

| Hạng mục | Giá trị | Ghi chú |
|---|---|---|
| Độ rộng dây tín hiệu | 0.15 – 0.2 mm | 0.1 mm ở vùng fan-out chân ESP32-P4 |
| Độ rộng dây nguồn | 0.5 – 1.5 mm | 1.5 mm cho VCC_5V/USB_5V, 1.0 mm cho 3V3 |
| Kích thước via (khoan / pad) | 0.3 / 0.5 mm và 0.3 / 0.6 mm | Via xuyên lớp |
| Clearance | 0.2 mm | Net class Default |
| Min track width | 0.1 mm | |
| Đồng tới mép board | 0.5 mm | |
| Clearance vùng đồng (zone) | 0.5 mm | Độ rộng tối thiểu 0.25 mm |

**Một số quy tắc / kỹ thuật layout được sử dụng:**

- Stackup Signal – GND – 3V3 – Signal, mặt phẳng GND liền ngay dưới lớp Top.
- Phủ đồng GND ở cả Top và Bottom.
- Tụ decoupling đặt sát chân nguồn ESP32-P4 (phần lớn ở mặt dưới, ngay dưới chip).
- Các cặp vi sai USB, MIPI-DSI/CSI, Ethernet đi song song theo cặp.
- Phần anten của ESP32-C6 đặt ra ngoài mép board.
- Dây nguồn đi rộng, ngắn; cuộn cảm và tụ của bộ buck đặt sát IC.
- DRC: 0 lỗi, 0 net chưa nối.

---

## 6. Tài liệu tham khảo

1. [ESP32-P4 Datasheet – Espressif](https://documentation.espressif.com/esp32-p4-chip-revision-v1.3_datasheet_en.pdf#product_overview)
2. [ESP32-P4 Hardware Design Guidelines – Espressif](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32p4/)
3. [ESP32-P4-Function-EV-Board Schematics v1.52 – Espressif](https://dl.espressif.com/dl/schematics/esp32-p4-function-ev-board-schematics_v1.52.pdf)
