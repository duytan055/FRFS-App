<div align="center">

# 🍜 FRFS

**Khám phá, chia sẻ và đánh giá quán ăn ngon tại Quy Nhơn**

[![Tải APK](https://img.shields.io/badge/Tải_về-APK_Android-198762?style=for-the-badge&logo=android&logoColor=white)](https://github.com/duytan055/FRFS-App/releases/latest)
![Phiên bản](https://img.shields.io/github/v/release/duytan055/FRFS-App?style=for-the-badge&color=257de0&label=Phiên%20bản)
![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## 📱 Giới thiệu

**FRFS** là ứng dụng di động giúp người dùng tìm quán ăn trên bản đồ, xem đánh giá thật từ cộng đồng, chỉ đường tới quán và chia sẻ những địa điểm ăn uống yêu thích của mình.

Mọi bài đăng và hình ảnh đều được **quản trị viên kiểm duyệt** trước khi hiển thị, giúp nội dung trên app luôn đáng tin cậy.

## 🖼️ Hình ảnh

| Bản đồ | Chi tiết quán | Xếp hạng | Hồ sơ |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/map.jpg" width="200"/> | <img src="screenshots/detail.jpg" width="200"/> | <img src="screenshots/ranking.jpg" width="200"/> | <img src="screenshots/profile.jpg" width="200"/> |

## ✨ Tính năng

- 🗺️ **Bản đồ quán ăn**: xem các quán quanh bạn, tự động định vị vị trí hiện tại
- 🧭 **Chỉ đường**: mở Google Maps dẫn đường tới quán chỉ với một chạm
- 🔍 **Tìm kiếm & lọc**: theo tên quán, món ăn và danh mục (Món nước, Hải sản, Ăn vặt…)
- ⭐ **Đánh giá & bình luận**: chấm sao, viết cảm nhận, kèm ảnh, trả lời đánh giá của người khác
- 🏆 **Bảng xếp hạng**: các quán được đánh giá cao nhất
- ➕ **Đăng quán mới**: chọn vị trí trên bản đồ, thêm ảnh và mô tả
- 🛡️ **Kiểm duyệt nội dung**: bài đăng và đánh giá có ảnh được duyệt qua trang quản trị
- 🔔 **Thông báo**: khi có đánh giá mới, câu trả lời hoặc kết quả kiểm duyệt
- 🔐 **Tài khoản an toàn**: đăng nhập email/mật khẩu hoặc Google, xác thực OTP qua email, bảo mật 2 lớp

## 📥 Tải về & cài đặt

> **Yêu cầu:** điện thoại Android 7.0 trở lên (hầu hết điện thoại hiện nay).

1. Vào mục [**Releases**](https://github.com/duytan055/FRFS-App/releases/latest) và tải file `.apk` mới nhất.
2. Mở file vừa tải trong **Quản lý tệp → Tải xuống**.
3. Nếu máy hỏi, cho phép **"Cài đặt ứng dụng không rõ nguồn gốc"** cho trình duyệt hoặc trình quản lý tệp.
4. Bấm **Cài đặt**.

<details>
<summary><b>⚠️ Máy hiện cảnh báo khi cài?</b></summary>

<br/>

Ứng dụng chưa được phát hành trên Google Play nên điện thoại có thể hiện cảnh báo. Đây là điều bình thường với ứng dụng cài từ file APK.

- **Google Play Protect** ("Ứng dụng không an toàn"): chọn **Thông tin chi tiết → Vẫn cài đặt**.
- **vivo** ("Bảo vệ siêu cấp"): bấm dòng chữ **"cấp quyền cài đặt"** ở cuối màn hình.
- **Xiaomi / OPPO / Samsung**: chọn **Vẫn cài đặt** hoặc **Tiếp tục**.
- Báo lỗi **"Sự cố khi phân tích cú pháp gói"**: file tải về chưa đầy đủ. Hãy tải lại bằng **Chrome** (không mở link trong Zalo/Messenger) và đợi tải xong hoàn toàn.

</details>

> 💡 Máy chủ dùng gói miễn phí nên **lần mở đầu tiên có thể mất khoảng 30–60 giây** để tải dữ liệu. Những lần sau sẽ nhanh hơn.

## 🛠️ Công nghệ sử dụng

**Ứng dụng di động**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MapLibre](https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white)

**Backend** – kiến trúc microservices với API Gateway

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Trang quản trị**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Hạ tầng & dịch vụ**

![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Neon](https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Upstash](https://img.shields.io/badge/Upstash-00E9A3?style=flat-square&logo=upstash&logoColor=black)
![pnpm](https://img.shields.io/badge/pnpm_+_Turborepo-F69220?style=flat-square&logo=pnpm&logoColor=white)

## 🏗️ Kiến trúc hệ thống

```
 ┌────────────────┐   ┌──────────────┐
 │  App Android   │   │ Web quản trị │
 │ (React Native) │   │ (React+Vite) │
 └───────┬────────┘   └──────┬───────┘
        │      HTTPS / JWT   │
        └─────────┬──────────┘
                  ▼
          ┌───────────────┐
          │  API Gateway  │
          └───┬─────┬─────┘
      ┌───────┘     │     └────────┐
      ▼             ▼              ▼
┌────────────┐ ┌────────────┐ ┌─────────────┐
│Auth service│ │Food service│ │Media service│
│ tài khoản, │ │ quán, đánh │ │   tải ảnh   │
│ OTP, Google│ │ giá, duyệt │ │             │
└─────┬──────┘ └─────┬──────┘ └──────┬──────┘
      │             │               │
      ▼             ▼               ▼
 PostgreSQL (Neon) · Redis (Upstash)   Cloudinary
```

## 🔒 Quyền riêng tư

- Vị trí chỉ được dùng để hiển thị bản đồ và chỉ đường, **không lưu lịch sử di chuyển**.
- Mật khẩu được mã hoá; email, ngày sinh và địa chỉ không hiển thị công khai.
- Chi tiết xem trong mục **Hồ sơ → Điều khoản & Chính sách** của ứng dụng.

## 👥 Nhóm phát triển

Dự án được thực hiện bởi **FRFS Team**.

Gặp lỗi hoặc có góp ý? Hãy tạo [Issue](https://github.com/duytan055/FRFS-App/issues) để nhóm hỗ trợ.

---

<div align="center">

© 2026 FRFS Team

</div>
