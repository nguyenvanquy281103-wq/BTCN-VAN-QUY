# 🚀 Hướng Dẫn Deploy Website Portfolio

## Website CV Cá Nhân - Nguyễn Văn Quý

---

## 📦 Chuẩn Bị Files

Website đã được build thành công! File sẵn sàng deploy nằm trong thư mục `dist/`.

### Cấu Trúc Sau Khi Build:

```
dist/
├── index.html          # File HTML chứa toàn bộ website
└── images/            # Thư mục chứa ảnh (được copy từ public/)
    ├── avatar.jpg
    ├── project-1.jpg
    ├── project-2.jpg
    ├── project-3.jpg
    ├── project-4.jpg
    ├── project-5.jpg
    └── project-6.jpg
```

**Lưu ý:** Vite đã bundle toàn bộ CSS và JavaScript vào file `index.html` duy nhất, giúp deploy cực kỳ đơn giản!

---

## 🌐 Phương Pháp 1: Deploy Lên GitHub Pages (KHUYẾN NGHỊ)

### Bước 1: Tạo Repository

1. Đăng nhập GitHub
2. Tạo repository mới với tên: `username.github.io` (thay `username` bằng tên GitHub của bạn)
3. Hoặc tạo repo bất kỳ, ví dụ: `portfolio`

### Bước 2: Clone Repository

```bash
git clone https://github.com/USERNAME/username.github.io.git
cd username.github.io
```

### Bước 3: Copy Files

Copy toàn bộ nội dung trong thư mục `dist/` vào repository:

```bash
# Copy index.html
# Copy thư mục images/
```

### Bước 4: Thay Đổi Thông Tin

#### 1. Thay Ảnh Đại Diện

```bash
# Replace file: images/avatar.jpg
# Với ảnh của bạn (tỷ lệ 1:1, tối thiểu 500x500px)
```

#### 2. Thay Ảnh Dự Án

```bash
# Replace 6 files:
images/project-1.jpg
images/project-2.jpg
images/project-3.jpg
images/project-4.jpg
images/project-5.jpg
images/project-6.jpg
```

#### 3. Sửa Thông Tin Trong index.html

Mở file `index.html` và tìm kiếm để thay đổi:

**Tên:**
```html
<!-- Tìm: NGUYỄN VĂN QUÝ -->
<!-- Thay bằng tên của bạn -->
```

**Số điện thoại:**
```html
<!-- Tìm: 077.404.3543 -->
<!-- Thay bằng số điện thoại của bạn -->
```

**Email:**
```html
<!-- Tìm: nguyenvanquy281103@gmail.com -->
<!-- Thay bằng email của bạn -->
```

**Các chức danh:**
```html
<!-- Tìm và sửa trong phần typing animation -->
'Kỹ Sư Xây Dựng',
'Chuyên Gia Quản Lý Dự Án',
'Giảng Viên Ngành Xây Dựng',
```

### Bước 5: Commit và Push

```bash
git add .
git commit -m "Initial portfolio website"
git push origin main
```

### Bước 6: Kích Hoạt GitHub Pages

1. Vào repository trên GitHub
2. Click **Settings**
3. Scroll xuống phần **Pages**
4. Chọn source: **main branch**
5. Click **Save**

### Bước 7: Truy Cập Website

Sau 2-3 phút, website sẽ có tại:

```
https://USERNAME.github.io
```

Hoặc nếu dùng repo custom:

```
https://USERNAME.github.io/portfolio
```

---

## 🔧 Phương Pháp 2: Deploy Lên Netlify

### Cách 1: Drag & Drop (Đơn Giản Nhất)

1. Truy cập [Netlify](https://www.netlify.com)
2. Đăng ký/Đăng nhập
3. Drag & drop thư mục `dist/` vào Netlify
4. Đợi deploy xong
5. Website có URL: `random-name.netlify.app`
6. Có thể đổi tên miễn phí

### Cách 2: Connect GitHub

1. Push code lên GitHub
2. Vào Netlify → New site from Git
3. Chọn repository
4. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Deploy

**Domain miễn phí:** `your-site.netlify.app`

---

## ☁️ Phương Pháp 3: Deploy Lên Vercel

1. Truy cập [Vercel](https://vercel.com)
2. Import GitHub repository
3. Framework preset: **Vite**
4. Deploy

**Domain miễn phí:** `your-site.vercel.app`

---

## 🌍 Phương Pháp 4: Deploy Lên Hosting Thông Thường

### Hosting hỗ trợ: cPanel, DirectAdmin, FTP

1. **Chuẩn bị files:**
   - Copy toàn bộ nội dung trong `dist/`

2. **Upload lên hosting:**
   - Truy cập File Manager hoặc FTP
   - Upload vào thư mục `public_html/` hoặc `www/`
   - Upload cả file `index.html` và thư mục `images/`

3. **Truy cập:**
   - `https://yourdomain.com`

---

## 📝 Checklist Trước Khi Deploy

- [ ] Đã thay ảnh đại diện (avatar.jpg)
- [ ] Đã thay 6 ảnh dự án
- [ ] Đã sửa tên trong HTML
- [ ] Đã sửa số điện thoại
- [ ] Đã sửa email
- [ ] Đã sửa các thông tin cá nhân
- [ ] Đã sửa kinh nghiệm làm việc
- [ ] Đã sửa học vấn
- [ ] Đã test trên local (mở index.html)
- [ ] Đã test responsive (F12 → Device toolbar)

---

## 🔍 Test Website Local

### Cách 1: Mở Trực Tiếp

```bash
# Mở file dist/index.html bằng trình duyệt
```

### Cách 2: Dùng Live Server

```bash
# Cài extension "Live Server" trong VS Code
# Right click dist/index.html → Open with Live Server
```

### Cách 3: Python Server

```bash
cd dist
python -m http.server 8000
# Mở: http://localhost:8000
```

### Cách 4: Node Server

```bash
npx serve dist
```

---

## 🎨 Tùy Chỉnh Sau Deploy

### 1. Thay Ảnh Nhanh

Nếu đã deploy lên GitHub Pages:

```bash
# Chỉ cần thay file ảnh trong thư mục images/
# Commit và push

git add images/
git commit -m "Update images"
git push
```

### 2. Sửa Nội Dung

```bash
# Sửa trong source code gốc (index.html ở root)
# Build lại

npm run build

# Copy dist/ vào repo GitHub
# Push
```

---

## 🚨 Troubleshooting

### Ảnh Không Hiển Thị

**Nguyên nhân:**  
Đường dẫn ảnh sai

**Giải pháp:**
```html
<!-- Đảm bảo đường dẫn trong HTML là: -->
<img src="/images/avatar.jpg">
<!-- KHÔNG phải: -->
<img src="images/avatar.jpg">
```

### Website Không Hiển Thị CSS/JS

**Nguyên nhân:**  
File index.html không được bundle đúng

**Giải pháp:**
```bash
# Build lại
npm run build

# Kiểm tra file dist/index.html
# Phải chứa <style> và <script> inline
```

### GitHub Pages Báo 404

**Nguyên nhân:**  
Settings chưa đúng

**Giải pháp:**
1. Vào Settings → Pages
2. Đảm bảo source: main branch
3. Folder: / (root)
4. Save và đợi 2-3 phút

---

## 📊 Tối Ưu SEO Sau Deploy

### 1. Google Search Console

1. Truy cập [Search Console](https://search.google.com/search-console)
2. Add property: website URL
3. Verify ownership
4. Submit sitemap (nếu có)

### 2. Google Analytics

Thêm vào `<head>` trong index.html:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 3. Meta Tags

Đã có sẵn trong HTML, nhưng nên customize:

```html
<title>TÊN BẠN - Chức Danh</title>
<meta name="description" content="Mô tả ngắn gọn về bạn">
```

---

## 🎯 Custom Domain (Optional)

### GitHub Pages + Custom Domain

1. Mua domain (ví dụ: namecheap.com, godaddy.com)
2. Settings → Pages → Custom domain
3. Nhập domain: `yourdomain.com`
4. Cấu hình DNS:
   ```
   A Record: 185.199.108.153
   A Record: 185.199.109.153
   A Record: 185.199.110.153
   A Record: 185.199.111.153
   ```
5. Đợi 24-48h DNS propagate

### Netlify + Custom Domain

1. Site settings → Domain management
2. Add custom domain
3. Netlify sẽ cung cấp DNS records
4. Cập nhật ở nhà cung cấp domain

---

## ⚡ Performance Optimization

### Đã Tối Ưu Sẵn

- ✅ CSS & JS được inline
- ✅ Single HTML file
- ✅ Lazy loading images
- ✅ Minified code
- ✅ Optimized animations

### Tối Ưu Thêm (Optional)

#### Compress Ảnh

Dùng tools:
- [TinyPNG](https://tinypng.com)
- [Squoosh](https://squoosh.app)
- [ImageOptim](https://imageoptim.com)

Giảm kích thước ảnh xuống < 200KB mỗi ảnh.

#### Convert sang WebP

```bash
# Dùng online tool hoặc command line
cwebp avatar.jpg -o avatar.webp
```

---

## 📱 Test Responsive

### Tools

1. **Chrome DevTools**
   - F12 → Toggle device toolbar
   - Test các kích thước: Mobile, Tablet, Desktop

2. **Online Tools**
   - [Responsive Design Checker](https://responsivedesignchecker.com)
   - [BrowserStack](https://www.browserstack.com)

### Devices Nên Test

- [ ] iPhone (Safari)
- [ ] Android (Chrome)
- [ ] iPad
- [ ] Desktop (1920x1080)
- [ ] Laptop (1366x768)

---

## 🎉 Hoàn Tất!

Website của bạn đã sẵn sàng online!

### Share Website

Chia sẻ link:
- ✅ LinkedIn profile
- ✅ Facebook
- ✅ CV/Resume
- ✅ Email signature
- ✅ Business cards

### Maintenance

- 🔄 Cập nhật thường xuyên (dự án mới, kinh nghiệm)
- 📊 Theo dõi analytics
- 🐛 Fix bugs nếu có
- 💬 Thu thập feedback

---

## 📞 Support

Nếu gặp vấn đề, tham khảo:
- README.md - Hướng dẫn chi tiết
- GitHub Issues
- Stack Overflow

---

**Chúc bạn thành công! 🚀**

*Nguyễn Văn Quý - Civil Engineer Portfolio*
