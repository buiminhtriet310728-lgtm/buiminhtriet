<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio - Tôi</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="container">
            <div class="logo">Portfolio</div>
            <ul class="nav-links">
                <li><a href="#home">Trang chủ</a></li>
                <li><a href="#about">Về tôi</a></li>
                <li><a href="#projects">Dự án</a></li>
                <li><a href="#contact">Liên hệ</a></li>
            </ul>
        </div>
    </nav>
    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Xin chào!</h1>
                <p class="subtitle">Tôi là Bùi Minh Triết </p>
                <p class="description">31/07/2008</p>
                <a href="#projects" class="btn btn-primary">Xem dự án của tôi</a>
            </div>
        </div>
    </section>
    <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            <h2>Về tôi</h2>
            <div class="about-content">
                <div class="about-text">
                    <p>
                        Tôi là tân sinh viên
                    </p>
                    <div class="skills">
                        <h3>Kỹ năng</h3>
                        <div class="skill-list">
                            <span class="skill-tag">HTML</span>                        
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- Projects Section -->
    <section id="projects" class="projects">
        <div class="container">
            <h2>Dự án của tôi</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <div class="project-image">
                        <div class="placeholder">Dự án 1</div>
                    </div>
                    <h3>Dự án 1</h3>
                    <p>Mô tả ngắn về dự án của bạn. Tôi đã tạo một website bán hàng tuyệt vời.</p>
                    <a href="#" class="link">Xem chi tiết →</a>
                </div>
                <div class="project-card">
                    <div class="project-image">
                        <div class="placeholder">Dự án 2</div>
                    </div>
                    <h3>Dự án 2</h3>
                    <p>Mô tả ngắn về dự án của bạn. Một ứng dụng quản lý nhiệm vụ hiệu quả.</p>
                    <a href="#" class="link">Xem chi tiết →</a>
                </div>
                <div class="project-card">
                    <div class="project-image">
                        <div class="placeholder">Dự án 3</div>
                    </div>
                    <h3>Dự án 3</h3>
                    <p>Mô tả ngắn về dự án của bạn. Một trang blog với thiết kế hiện đại.</p>
                    <a href="#" class="link">Xem chi tiết →</a>
                </div>
            </div>
        </div>
    </section>
    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2>Liên hệ với tôi</h2>
            <div class="contact-content">
                <p>Tôi rất vui lòng nhận được tin nhắn từ bạn!</p>
                <div class="contact-links">
                    <a href="mailto:email@example.com" class="contact-link">buiminhtriet310728@gmail.com</a>
                    <a href="https://github.com" target="_blank" class="contact-link">💻 GitHub</a>
                    <a href="https://linkedin.com" target="_blank" class="contact-link">💼 LinkedIn</a>
                </div>
            </div>
        </div>
    </section>
    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2026 Portfolio của tôi. Tất cả quyền được bảo lưu.</p>
        </div>
    </footer>
    <script src="script.js"></script>
</body>
</html>
