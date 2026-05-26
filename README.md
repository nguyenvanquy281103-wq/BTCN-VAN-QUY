# 🏗️ Portfolio Website - Nguyễn Văn Quý

## Kỹ Sư Xây Dựng | Chuyên Gia Quản Lý Dự Án | Giảng Viên

Website CV cá nhân chuyên nghiệp dạng Portfolio cho kỹ sư xây dựng và giảng viên ngành xây dựng.

---

## 📋 Mục Lục

- [Giới Thiệu](#giới-thiệu)
- [Tính Năng](#tính-năng)
- [Cấu Trúc Dự Án](#cấu-trúc-dự-án)
- [Hướng Dẫn Cài Đặt](#hướng-dẫn-cài-đặt)
- [Hướng Dẫn Tùy Chỉnh](#hướng-dẫn-tùy-chỉnh)
- [Deploy Lên GitHub Pages](#deploy-lên-github-pages)
- [Tối Ưu SEO](#tối-ưu-seo)
- [Công Nghệ Sử Dụng](#công-nghệ-sử-dụng)

---

## 🎯 Giới Thiệu

Website portfolio chuyên nghiệp được thiết kế dành riêng cho:
- **Kỹ sư xây dựng** với 7 năm kinh nghiệm
- **Chuyên gia quản lý dự án** và thi công
- **Giảng viên chuyên ngành xây dựng**

### ✨ Đặc Điểm Nổi Bật

- ✅ Thiết kế hiện đại, sang trọng, chuyên nghiệp
- ✅ Responsive hoàn hảo trên mọi thiết bị
- ✅ Hiệu ứng animation mượt mà
- ✅ Tối ưu SEO và hiệu suất
- ✅ Static HTML/CSS/JS - Không cần server
- ✅ Sẵn sàng deploy lên GitHub Pages

---

## 🚀 Tính Năng

### 1. Hero Section
- ✨ Typing animation cho chức danh
- 📊 Thống kê số liệu động (animated counters)
- 🖼️ Ảnh đại diện chuyên nghiệp với hiệu ứng
- 🎨 Gradient background đẹp mắt
- 🔽 Scroll indicator

### 2. Giới Thiệu
- 📝 Nội dung giới thiệu chi tiết và chuyên nghiệp
- 🎯 Mục tiêu nghề nghiệp
- 💎 Giá trị cốt lõi
- 🏆 Thành tựu nổi bật
- 💭 Triết lý làm việc

### 3. Kinh Nghiệm
- ⏱️ Timeline hiện đại với hiệu ứng
- 🏢 5+ vị trí công việc
- ⭐ Chi tiết thành tựu từng vị trí
- 🎨 Animation khi scroll

### 4. Học Vấn & Chứng Chỉ
- 🎓 Bằng cấp đại học và cao học
- 📜 4 chứng chỉ hành nghề hạng III
- 💳 Card design đẹp mắt

### 5. Kỹ Năng
- 📊 Progress bar animated
- 🛠️ 7 kỹ năng chuyên môn
- 💻 7 phần mềm chuyên dụng
- 🤝 6 kỹ năng mềm

### 6. Portfolio Dự Án
- 🏗️ 6 dự án xây dựng tiêu biểu
- 🖼️ Ảnh minh họa chất lượng cao
- 🎯 Hover effect chuyên nghiệp
- 📱 Grid layout responsive

### 7. Liên Hệ
- 📧 Form liên hệ đầy đủ
- 📞 Thông tin liên lạc
- 🌐 Social media links
- 🗺️ Google Maps placeholder

### 8. Tính Năng Khác
- 🔝 Back to top button
- 📱 Mobile menu responsive
- 🎨 Sticky navigation
- ⚡ Loading animation
- 🌈 Scroll reveal animation
- 📊 Scroll progress indicator

---

## 📁 Cấu Trúc Dự Án

```
portfolio-website/
│
├── index.html          # File HTML chính
├── style.css           # File CSS styling
├── script.js           # File JavaScript
├── README.md           # Hướng dẫn sử dụng
│
└── public/
    └── images/
        ├── avatar.jpg      # Ảnh đại diện
        ├── project-1.jpg   # Nhà phố hiện đại
        ├── project-2.jpg   # Biệt thự vườn
        ├── project-3.jpg   # Trung tâm thương mại
        ├── project-4.jpg   # Nhà máy sản xuất
        ├── project-5.jpg   # Nhà cao tầng BIM
        └── project-6.jpg   # Dự án giảng dạy
```

---

## 💾 Hướng Dẫn Cài Đặt

### Phương Pháp 1: Chạy Trực Tiếp (Đơn Giản Nhất)

1. **Download toàn bộ files**
2. **Mở file `index.html` bằng trình duyệt**
3. **Hoàn tất!** ✅

### Phương Pháp 2: Sử dụng Live Server (Khuyến Nghị)

1. Cài đặt extension "Live Server" trong VS Code
2. Click chuột phải vào `index.html`
3. Chọn "Open with Live Server"

### Phương Pháp 3: Sử dụng Python Server

```bash
# Python 3
python -m http.server 8000

# Mở browser: http://localhost:8000
```

---

## 🎨 Hướng Dẫn Tùy Chỉnh

### 1. Thay Đổi Ảnh Đại Diện

**Cách 1: Thay file trực tiếp**
```
1. Chuẩn bị ảnh của bạn (tỷ lệ 1:1, kích thước tối thiểu 500x500px)
2. Đổi tên ảnh thành "avatar.jpg"
3. Copy vào thư mục: public/images/
4. Replace file cũ
5. Refresh website - Ảnh tự động cập nhật!
```

**Cách 2: Thay đổi trong code**
```html
<!-- Tìm dòng này trong index.html (line ~170) -->
<img src="images/avatar.jpg" alt="Nguyen Van Quy" class="profile-image">

<!-- Thay đổi thành -->
<img src="images/ten-anh-cua-ban.jpg" alt="Nguyen Van Quy" class="profile-image">
```

### 2. Thay Đổi Ảnh Dự Án

```
1. Chuẩn bị 6 ảnh dự án (tỷ lệ 16:9 hoặc 4:3)
2. Đổi tên: project-1.jpg, project-2.jpg, ..., project-6.jpg
3. Copy vào: public/images/
4. Replace các file cũ
5. Refresh website!
```

**Hoặc sửa trong code:**
```html
<!-- Tìm các dòng này (line ~600+) -->
<img src="images/project-1.jpg" alt="Project">
```

### 3. Thay Đổi Thông Tin Cá Nhân

**Mở file `index.html` và tìm các section:**

#### Tên và Chức Danh (line ~90)
```html
<h1 class="hero-title">
    Xin chào, Tôi là<br>
    <span class="gradient-text">TÊN CỦA BẠN</span>
</h1>
```

#### Số Điện Thoại và Email (line ~730)
```html
<a href="tel:SODIENTHOAI">077.404.3543</a>
<a href="mailto:EMAIL">nguyenvanquy281103@gmail.com</a>
```

#### Các Chức Danh trong Typing Animation
**Mở file `script.js` (line ~80):**
```javascript
const texts = [
    'Chức Danh 1',
    'Chức Danh 2',
    'Chức Danh 3',
    'Chức Danh 4'
];
```

### 4. Thay Đổi Màu Sắc

**Mở file `style.css` và sửa ở phần :root (line ~20):**

```css
:root {
    /* Màu chính - Xanh Dương */
    --primary-blue: #1a365d;
    --primary-blue-light: #2c5282;
    
    /* Màu nhấn - Đỏ */
    --accent-red: #e53e3e;
    --accent-red-light: #fc8181;
}
```

**Đề xuất màu sắc:**
- **Xanh lá:** `#2f855a`, `#48bb78`
- **Cam:** `#c05621`, `#ed8936`
- **Tím:** `#553c9a`, `#9f7aea`
- **Xám đen:** `#1a202c`, `#2d3748`

### 5. Thay Đổi Font Chữ

**Trong file `index.html` (line ~25):**
```html
<link href="https://fonts.googleapis.com/css2?family=TÊN-FONT&display=swap" rel="stylesheet">
```

**Trong file `style.css`:**
```css
body {
    font-family: 'TÊN-FONT', sans-serif;
}
```

**Gợi ý font đẹp:**
- **Montserrat** - Hiện đại, clean
- **Roboto** - Dễ đọc, chuyên nghiệp
- **Inter** - Sắc nét, công nghệ
- **Raleway** - Thanh lịch

### 6. Thêm/Sửa Nội Dung

#### Thêm Kinh Nghiệm Làm Việc
```html
<!-- Copy template này và điền thông tin -->
<div class="timeline-item">
    <div class="timeline-marker">
        <i class="fas fa-building"></i>
    </div>
    <div class="timeline-content">
        <div class="timeline-date">
            <i class="far fa-calendar-alt"></i>
            NĂM - NĂM
        </div>
        <h3 class="timeline-title">CHỨC VỤ</h3>
        <h4 class="timeline-company">
            <i class="fas fa-briefcase"></i>
            TÊN CÔNG TY
        </h4>
        <p class="timeline-description">
            MÔ TẢ CÔNG VIỆC
        </p>
        <ul class="timeline-achievements">
            <li><i class="fas fa-star"></i> Thành tựu 1</li>
            <li><i class="fas fa-star"></i> Thành tựu 2</li>
        </ul>
    </div>
</div>
```

#### Thêm Kỹ Năng Mới
```html
<div class="skill-item">
    <div class="skill-header">
        <span class="skill-name">TÊN KỸ NĂNG</span>
        <span class="skill-percentage">90%</span>
    </div>
    <div class="skill-bar">
        <div class="skill-progress" data-progress="90"></div>
    </div>
</div>
```

#### Thêm Dự Án Mới
```html
<div class="portfolio-item">
    <div class="portfolio-image">
        <img src="images/project-X.jpg" alt="Tên Dự Án">
        <div class="portfolio-overlay">
            <div class="portfolio-content">
                <h3>TÊN DỰ ÁN</h3>
                <p>MÔ TẢ DỰ ÁN</p>
                <div class="portfolio-tech">
                    <span><i class="fas fa-tools"></i> Công nghệ 1</span>
                    <span><i class="fas fa-cube"></i> Công nghệ 2</span>
                </div>
            </div>
        </div>
    </div>
    <div class="portfolio-info">
        <h3>TÊN DỰ ÁN</h3>
        <span class="portfolio-category">DANH MỤC</span>
    </div>
</div>
```

---

## 🌐 Deploy Lên GitHub Pages

### Bước 1: Tạo Repository

```bash
# 1. Tạo repo mới trên GitHub với tên: username.github.io
# 2. Clone về máy
git clone https://github.com/USERNAME/username.github.io.git

# 3. Copy tất cả files vào folder vừa clone
```

### Bước 2: Cấu Trúc Files

```
username.github.io/
│
├── index.html
├── style.css
├── script.js
└── images/
    ├── avatar.jpg
    ├── project-1.jpg
    └── ...
```

⚠️ **LƯU Ý:** Đảm bảo đường dẫn ảnh trong HTML là `images/` chứ không phải `public/images/`

### Bước 3: Push Lên GitHub

```bash
git add .
git commit -m "Initial portfolio website"
git push origin main
```

### Bước 4: Kích Hoạt GitHub Pages

1. Vào **Settings** của repository
2. Chọn **Pages** ở sidebar
3. Source: chọn **main branch**
4. Save

### Bước 5: Truy Cập Website

```
https://USERNAME.github.io
```

🎉 **Website của bạn đã online!**

---

## 🔍 Tối Ưu SEO

### 1. Meta Tags (Đã có sẵn)

```html
<title>Nguyễn Văn Quý - Kỹ Sư Xây Dựng</title>
<meta name="description" content="...">
<meta name="keywords" content="...">
```

### 2. Thêm Google Analytics

**Thêm vào `<head>` trong index.html:**
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 3. Tối Ưu Ảnh

- Sử dụng format WebP cho ảnh nhẹ hơn
- Resize ảnh về kích thước phù hợp
- Compress ảnh bằng TinyPNG hoặc Squoosh

### 4. Sitemap.xml

**Tạo file `sitemap.xml`:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://username.github.io/</loc>
    <priority>1.0</priority>
  </url>
</urlset>
```

### 5. Robots.txt

**Tạo file `robots.txt`:**
```
User-agent: *
Allow: /
Sitemap: https://username.github.io/sitemap.xml
```

---

## 🛠️ Công Nghệ Sử Dụng

### Frontend
- ✅ **HTML5** - Cấu trúc semantic
- ✅ **CSS3** - Styling hiện đại với flexbox, grid
- ✅ **JavaScript (Vanilla)** - Logic và tương tác
- ✅ **Font Awesome 6** - Icons chuyên nghiệp
- ✅ **Google Fonts** - Typography đẹp

### Tính Năng CSS
- ✅ CSS Variables
- ✅ CSS Grid & Flexbox
- ✅ CSS Animations & Transitions
- ✅ Responsive Design
- ✅ Gradient Backgrounds

### Tính Năng JavaScript
- ✅ Typing Animation
- ✅ Smooth Scrolling
- ✅ Scroll Reveal
- ✅ Counter Animation
- ✅ Skill Bar Animation
- ✅ Form Validation
- ✅ Mobile Menu Toggle
- ✅ Lazy Loading
- ✅ Progress Indicator

---

## 📱 Responsive Breakpoints

```css
/* Desktop */
> 1024px - Full layout

/* Tablet */
768px - 1024px - 2 columns

/* Mobile */
< 768px - 1 column, stacked

/* Small Mobile */
< 480px - Optimized for small screens
```

---

## ⚡ Tối Ưu Hiệu Suất

### Đã Tối Ưu
- ✅ Minify CSS/JS trong production
- ✅ Lazy loading cho ảnh
- ✅ Debounce scroll events
- ✅ CSS animations với GPU acceleration
- ✅ Optimized images

### Cách Minify Files

**CSS:**
```bash
# Sử dụng online tool: https://cssminifier.com
# Hoặc CLI tool
npm install -g clean-css-cli
cleancss -o style.min.css style.css
```

**JavaScript:**
```bash
# Sử dụng online tool: https://javascript-minifier.com
# Hoặc CLI tool
npm install -g terser
terser script.js -o script.min.js
```

---

## 🎨 Customization Tips

### 1. Thay Đổi Animation Speed
```css
/* Trong style.css, tìm */
--transition-fast: all 0.2s ease;
--transition-base: all 0.3s ease;
--transition-slow: all 0.5s ease;

/* Thay đổi thời gian (giây) theo ý muốn */
```

### 2. Thay Đổi Typing Speed
```javascript
// Trong script.js, tìm (line ~85)
typingSpeed = 100; // Giảm = nhanh hơn, Tăng = chậm hơn
```

### 3. Thay Đổi Scroll Reveal Trigger
```javascript
// Trong script.js, tìm (line ~270)
const elementVisible = 150; // Khoảng cách trigger animation
```

---

## 🐛 Troubleshooting

### Ảnh Không Hiển Thị
```
✓ Kiểm tra đường dẫn: images/avatar.jpg (không có dấu / ở đầu)
✓ Kiểm tra tên file: phải chính xác, phân biệt hoa/thường
✓ Kiểm tra format: .jpg, .jpeg, .png
✓ Kiểm tra kích thước: không quá lớn (< 5MB)
```

### Animation Không Chạy
```
✓ Mở Console (F12) kiểm tra lỗi JavaScript
✓ Đảm bảo file script.js được load
✓ Clear cache browser (Ctrl + F5)
```

### Mobile Menu Không Hoạt Động
```
✓ Kiểm tra JavaScript có lỗi không
✓ Kiểm tra ID elements: mobileToggle, navMenu
✓ Test trên nhiều browsers
```

### Form Không Gửi
```
✓ Form hiện tại chỉ là demo
✓ Cần kết nối backend để gửi email thực
✓ Có thể dùng services: Formspree, EmailJS, Netlify Forms
```

---

## 📧 Hỗ Trợ & Liên Hệ

### Thông Tin Liên Hệ
- 📞 **Phone:** 077.404.3543
- 📧 **Email:** nguyenvanquy281103@gmail.com

### Resources Hữu Ích
- 🎨 **Icons:** [Font Awesome](https://fontawesome.com)
- 🖼️ **Images:** [Unsplash](https://unsplash.com), [Pexels](https://pexels.com)
- 🎨 **Colors:** [Coolors](https://coolors.co)
- 🔤 **Fonts:** [Google Fonts](https://fonts.google.com)
- 🖌️ **Design:** [Dribbble](https://dribbble.com)

---

## 📄 License

**Free to use** - Bạn có thể tự do sử dụng, chỉnh sửa và phát triển thêm.

---

## 🙏 Credits

- **Design & Development:** Professional Portfolio Template
- **Icons:** Font Awesome
- **Fonts:** Google Fonts (Poppins, Playfair Display)
- **Inspiration:** Modern Engineering Portfolio Designs

---

## 🎯 Checklist Trước Khi Deploy

- [ ] Thay tất cả thông tin cá nhân
- [ ] Thay ảnh đại diện
- [ ] Thay 6 ảnh dự án
- [ ] Cập nhật số điện thoại & email
- [ ] Cập nhật social media links
- [ ] Kiểm tra responsive trên mobile
- [ ] Test tất cả links
- [ ] Test form liên hệ
- [ ] Optimize ảnh (compress)
- [ ] Thêm Google Analytics (optional)
- [ ] Test trên nhiều browsers
- [ ] Check SEO meta tags

---

## 🚀 Next Steps

### Nâng Cấp Tương Lai
1. **Backend Integration**
   - Kết nối form với email service
   - Admin panel để quản lý nội dung

2. **Advanced Features**
   - Blog section
   - Testimonials slider
   - Certificate gallery
   - Video portfolio

3. **Analytics**
   - Google Analytics
   - Visitor counter
   - Contact tracking

4. **Internationalization**
   - English version
   - Language switcher

---

## 💡 Tips & Best Practices

### Content
- ✅ Viết nội dung ngắn gọn, súc tích
- ✅ Highlight thành tựu quan trọng
- ✅ Sử dụng số liệu cụ thể
- ✅ Cập nhật thường xuyên

### Design
- ✅ Giữ phong cách nhất quán
- ✅ Sử dụng ảnh chất lượng cao
- ✅ Đừng dùng quá nhiều màu sắc
- ✅ White space là bạn của bạn

### Performance
- ✅ Optimize images trước khi upload
- ✅ Minify CSS/JS cho production
- ✅ Test tốc độ tải trang
- ✅ Mobile-first approach

---

## 📊 Performance Metrics

### Target Scores
- ✅ **PageSpeed Insights:** > 90
- ✅ **GTmetrix:** A grade
- ✅ **Load Time:** < 3 seconds
- ✅ **Mobile Friendly:** Yes

### Test Tools
- [Google PageSpeed Insights](https://pagespeed.web.dev)
- [GTmetrix](https://gtmetrix.com)
- [WebPageTest](https://www.webpagetest.org)

---

**🎉 Chúc bạn thành công với website portfolio của mình!** 🎉

---

*Last Updated: 2024*
*Version: 1.0.0*
