# 📖 HƯỚNG DẪN SỬ DỤNG NHANH

## Website Portfolio Kỹ Sư Xây Dựng - Nguyễn Văn Quý

---

## 🚀 BƯỚC 1: XEM WEBSITE NGAY

### Cách 1: Mở file HTML trực tiếp
```
1. Mở thư mục dự án
2. Nhấp đúp vào file: index.html
3. Website sẽ mở trong trình duyệt
```

### Cách 2: Build và xem bản production
```bash
npm run build
# Mở file: dist/index.html
```

---

## 🖼️ BƯỚC 2: THAY ẢNH CỦA BẠN

### Thay ảnh đại diện:

1. Chuẩn bị ảnh của bạn:
   - Kích thước: 500x500px trở lên
   - Tỷ lệ: 1:1 (vuông)
   - Format: JPG hoặc PNG

2. Đổi tên ảnh thành: `avatar.jpg`

3. Copy vào: `public/images/avatar.jpg` (thay file cũ)

4. Refresh website → Ảnh tự động cập nhật!

### Thay ảnh dự án:

1. Chuẩn bị 6 ảnh dự án
   - Kích thước: 800x600px trở lên
   - Tỷ lệ: 4:3 hoặc 16:9
   - Format: JPG hoặc PNG

2. Đổi tên:
   - `project-1.jpg`
   - `project-2.jpg`
   - `project-3.jpg`
   - `project-4.jpg`
   - `project-5.jpg`
   - `project-6.jpg`

3. Copy vào: `public/images/` (thay các file cũ)

4. Refresh website!

---

## ✏️ BƯỚC 3: SỬA THÔNG TIN CÁ NHÂN

Mở file `index.html` bằng Notepad++ hoặc VS Code:

### 3.1. Thay TÊN

Tìm và thay thế:
```
NGUYỄN VĂN QUÝ
→ TÊN CỦA BẠN
```

### 3.2. Thay SỐ ĐIỆN THOẠI

Tìm và thay thế:
```
077.404.3543
→ SỐ CỦA BẠN

tel:0774043543
→ tel:SODIENTHOAICUABAN (không dấu cách, không chấm)
```

### 3.3. Thay EMAIL

Tìm và thay thế:
```
nguyenvanquy281103@gmail.com
→ EMAIL CỦA BẠN
```

### 3.4. Sửa CHỨC DANH

Tìm đoạn này trong `script.js` (hoặc trong `<script>` của index.html):
```javascript
const texts = [
    'Kỹ Sư Xây Dựng',          // Thay chức danh 1
    'Chuyên Gia Quản Lý Dự Án',  // Thay chức danh 2
    'Giảng Viên Ngành Xây Dựng', // Thay chức danh 3
    'Chuyên Gia BIM'            // Thay chức danh 4
];
```

---

## 📝 BƯỚC 4: TÙY CHỈNH NỘI DUNG

### Sửa phần GIỚI THIỆU

Tìm `<section id="about"` trong index.html và sửa nội dung theo ý bạn.

### Sửa KINH NGHIỆM LÀM VIỆC

Tìm `<section id="experience"` và:
- Thay tên công ty
- Thay chức vụ
- Thay thời gian
- Sửa mô tả công việc
- Sửa thành tựu

### Sửa HỌC VẤN

Tìm `<section id="education"` và cập nhật thông tin trường, chuyên ngành, năm.

### Sửa KỸ NĂNG

Tìm `<section id="skills"` và:
- Thêm/bớt/sửa tên kỹ năng
- Sửa % thành thạo (data-progress)

### Sửa DỰ ÁN

Tìm `<section id="portfolio"` và:
- Sửa tên dự án
- Sửa mô tả
- Sửa công nghệ sử dụng

---

## 🎨 BƯỚC 5: THAY ĐỔI MÀU SẮC (Optional)

Mở file `style.css` hoặc tìm `<style>` trong index.html:

```css
:root {
    /* Màu chính - Xanh Dương */
    --primary-blue: #1a365d;     /* Thay mã màu này */
    
    /* Màu nhấn - Đỏ */
    --accent-red: #e53e3e;       /* Thay mã màu này */
}
```

**Gợi ý màu đẹp:**
- Xanh lá: `#2f855a`
- Cam: `#c05621`
- Tím: `#553c9a`
- Xám: `#2d3748`

---

## 🌐 BƯỚC 6: ĐĂNG LÊN INTERNET

### Phương án A: GitHub Pages (MIỄN PHÍ - KHUYẾN NGHỊ)

1. **Tạo tài khoản GitHub** (nếu chưa có): github.com

2. **Tạo repository mới:**
   - Tên: `username.github.io` (thay username = tên GitHub của bạn)
   - Public
   - Không tích "Add README"

3. **Upload files:**
   
   **Cách 1: Upload trên web**
   ```
   - Build website: npm run build
   - Vào GitHub repository
   - Click "uploading an existing file"
   - Kéo thả TẤT CẢ files trong thư mục dist/
   - Commit changes
   ```

   **Cách 2: Dùng Git (nếu biết)**
   ```bash
   # Build website
   npm run build
   
   # Copy nội dung dist/ ra một thư mục mới
   # Trong thư mục đó:
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/username.github.io.git
   git push -u origin main
   ```

4. **Kích hoạt GitHub Pages:**
   - Vào Settings của repository
   - Sidebar: Pages
   - Source: main branch
   - Folder: / (root)
   - Save

5. **Đợi 2-3 phút, truy cập:**
   ```
   https://USERNAME.github.io
   ```

### Phương án B: Netlify (MIỄN PHÍ, DỄ NHẤT)

1. Vào **netlify.com** → Sign up (dùng GitHub)

2. Build website:
   ```bash
   npm run build
   ```

3. **Kéo thả thư mục `dist/` vào Netlify**

4. Đợi 30 giây → Website online!

5. Link: `random-name.netlify.app` (có thể đổi tên)

---

## ✅ CHECKLIST HOÀN THÀNH

Trước khi deploy, kiểm tra:

- [ ] Đã thay ảnh đại diện
- [ ] Đã thay 6 ảnh dự án  
- [ ] Đã sửa tên
- [ ] Đã sửa số điện thoại
- [ ] Đã sửa email
- [ ] Đã sửa chức danh
- [ ] Đã sửa giới thiệu
- [ ] Đã sửa kinh nghiệm
- [ ] Đã sửa học vấn
- [ ] Đã sửa kỹ năng
- [ ] Đã sửa dự án
- [ ] Đã test trên điện thoại
- [ ] Đã test tất cả link

---

## 🔧 TEST TRÊN ĐIỆN THOẠI

1. **Trên máy tính:**
   - Mở website
   - Nhấn F12
   - Click icon điện thoại ở góc trái trên
   - Chọn "iPhone 12" hoặc "Galaxy S10"
   - Kiểm tra hiển thị

2. **Trên điện thoại thật:**
   - Sau khi deploy lên GitHub Pages/Netlify
   - Mở link trên điện thoại
   - Kiểm tra tất cả tính năng

---

## 🐛 SỬA LỖI THƯỜNG GẶP

### Lỗi: Ảnh không hiển thị

**Nguyên nhân:** Đường dẫn sai

**Cách sửa:** 
```html
<!-- Phải là: -->
<img src="/images/avatar.jpg">

<!-- Không phải: -->
<img src="images/avatar.jpg">
```

### Lỗi: Website không có CSS

**Nguyên nhân:** Chưa build hoặc build sai

**Cách sửa:**
```bash
# Build lại
npm run build

# Dùng file trong dist/ để deploy
```

### Lỗi: Không thấy thay đổi

**Nguyên nhân:** Cache trình duyệt

**Cách sửa:**
```
Nhấn Ctrl + Shift + R (Windows)
hoặc Cmd + Shift + R (Mac)
```

---

## 💡 MẸO HAY

### 1. Tìm và thay nhanh

Dùng Notepad++ hoặc VS Code:
- Nhấn `Ctrl + H`
- Tìm: `nội dung cũ`
- Thay: `nội dung mới`
- Replace All

### 2. Backup trước khi sửa

Copy toàn bộ thư mục dự án sang một chỗ khác để có bản backup.

### 3. Sửa từng bước

Sửa một thứ → Test → Sửa tiếp
Không sửa hết rồi mới test!

### 4. Dùng Git để lưu version

```bash
git add .
git commit -m "Đã sửa thông tin cá nhân"
```

---

## 🎯 SAU KHI DEPLOY

### Chia sẻ website:

1. **LinkedIn:** Thêm vào profile → Website
2. **CV/Resume:** Thêm link website
3. **Email signature:** Thêm link
4. **Facebook:** Share lên tường
5. **Zalo:** Gửi cho bạn bè

### Cập nhật thường xuyên:

- Thêm dự án mới
- Cập nhật kinh nghiệm
- Thêm chứng chỉ
- Cập nhật kỹ năng

---

## 📞 HỖ TRỢ

Nếu gặp khó khăn:

1. Đọc lại file `README.md` (hướng dẫn chi tiết)
2. Đọc file `DEPLOY.md` (hướng dẫn deploy)
3. Google: "vite deploy github pages"
4. YouTube: "cách deploy website lên github pages"

---

## 🎉 HOÀN TẤT!

Chúc bạn thành công với website portfolio của mình!

**Website template được thiết kế chuyên nghiệp cho:**
- Kỹ sư xây dựng
- Kiến trúc sư
- Quản lý dự án
- Giảng viên

**Tính năng nổi bật:**
✅ Thiết kế hiện đại, chuyên nghiệp
✅ Responsive hoàn hảo
✅ Tốc độ tải nhanh
✅ Tối ưu SEO
✅ Dễ tùy chỉnh
✅ Deploy đơn giản

---

**Made with ❤️ for Engineers**

*Version 1.0.0 - 2024*
