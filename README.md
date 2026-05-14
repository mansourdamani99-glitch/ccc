<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - تسجيل الدخول</title>
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Supabase JS Library -->
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            color: #eef5ff;
            scroll-behavior: smooth;
            overflow-x: hidden;
            position: relative;
        }

        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255,255,200,0.8);
            animation: floatStar linear infinite;
        }

        @keyframes floatStar {
            0% { transform: translateY(0vh) translateX(0) rotate(0deg); opacity: 0.3; }
            50% { opacity: 1; }
            100% { transform: translateY(100vh) translateX(20px) rotate(360deg); opacity: 0.2; }
        }

        .container {
            position: relative;
            z-index: 2;
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        .glow-text {
            text-shadow: 0 0 6px #b0f0ff, 0 0 12px #4effdc, 0 0 20px #00a6c4;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(0,255,255,0.2);
        }

        .logo i { font-size: 2rem; color: #0ff; margin-left: 0.5rem; }
        
        .nav-links { display: flex; gap: 1rem; flex-wrap: wrap; }
        
        .nav-links a {
            color: #eef5ff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            transition: 0.2s;
            cursor: pointer;
        }
        
        .nav-links a:hover, .nav-links a.active { 
            background: rgba(0, 255, 255, 0.2); 
            text-shadow: 0 0 6px cyan; 
        }
        
        /* Auth Modal */
        .auth-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            backdrop-filter: blur(12px);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
            visibility: hidden;
            opacity: 0;
            transition: all 0.3s ease;
        }
        
        .auth-overlay.active {
            visibility: visible;
            opacity: 1;
        }
        
        .auth-card {
            background: linear-gradient(135deg, #0a1628, #061020);
            border: 2px solid #0ff;
            border-radius: 2rem;
            padding: 2rem;
            width: 90%;
            max-width: 450px;
            box-shadow: 0 0 50px rgba(0,255,255,0.3);
            text-align: center;
        }
        
        .auth-card h3 {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: #0ff;
        }
        
        .auth-toggle {
            display: flex;
            gap: 1rem;
            justify-content: center;
            margin-bottom: 1.5rem;
        }
        
        .auth-toggle button {
            background: transparent;
            border: none;
            font-size: 1.2rem;
            font-weight: bold;
            padding: 0.5rem 1.5rem;
            border-radius: 40px;
            cursor: pointer;
            color: #ccc;
            transition: 0.2s;
        }
        
        .auth-toggle button.active {
            background: #0ff;
            color: #000;
            box-shadow: 0 0 15px cyan;
        }
        
        .auth-input {
            width: 100%;
            padding: 0.8rem 1rem;
            margin: 0.8rem 0;
            background: rgba(20,30,55,0.8);
            border: 1px solid #0ff;
            border-radius: 60px;
            color: white;
            font-family: 'Cairo', sans-serif;
            outline: none;
            font-size: 1rem;
        }
        
        .auth-btn {
            background: linear-gradient(95deg, #00b8b0, #0088aa);
            width: 100%;
            padding: 0.8rem;
            border: none;
            border-radius: 60px;
            font-weight: bold;
            color: white;
            font-size: 1.1rem;
            margin-top: 0.8rem;
            cursor: pointer;
            transition: 0.2s;
        }
        
        .auth-btn:hover { 
            background: #00d4ff; 
            transform: scale(1.02); 
            box-shadow: 0 0 20px cyan; 
        }
        
        .close-auth {
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 2rem;
            cursor: pointer;
            color: #0ff;
            transition: 0.2s;
        }
        
        .close-auth:hover {
            transform: scale(1.2);
        }
        
        .user-info-bar {
            background: rgba(0,255,255,0.2);
            border-radius: 40px;
            padding: 0.3rem 1rem;
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }
        
        .logout-btn {
            background: rgba(255,100,100,0.3);
            border: 1px solid #ff6666;
            padding: 0.3rem 0.8rem;
            border-radius: 30px;
            color: #ffaaaa;
            cursor: pointer;
            font-family: 'Cairo', sans-serif;
            transition: 0.2s;
        }
        
        .logout-btn:hover {
            background: rgba(255,100,100,0.6);
        }
        
        .page { 
            display: none; 
            animation: fadeSlide 0.5s ease-out; 
            background: rgba(8,12,25,0.55); 
            backdrop-filter: blur(2px); 
            border-radius: 2rem; 
            padding: 2rem; 
            margin-top: 1rem; 
            border: 1px solid rgba(0,255,255,0.25); 
        }
        
        .active-page { display: block; }
        
        @keyframes fadeSlide { 
            from { opacity: 0; transform: translateY(15px);}
            to { opacity: 1; transform: translateY(0);}
        }
        
        .card { 
            background: rgba(0,0,0,0.65); 
            backdrop-filter: blur(5px); 
            border-radius: 1.5rem; 
            padding: 1.5rem; 
            transition: 0.25s; 
            border: 1px solid rgba(0,255,255,0.3); 
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 0 20px rgba(0,255,255,0.3);
        }
        
        .btn { 
            background: linear-gradient(95deg, #00b8b0, #0088aa); 
            border: none; 
            padding: 0.7rem 1.4rem; 
            border-radius: 2rem; 
            font-family: 'Cairo', sans-serif; 
            font-weight: bold; 
            color: white; 
            cursor: pointer; 
            transition: 0.2s; 
        }
        
        .btn-outline { 
            background: transparent; 
            border: 1px solid #0ff; 
            color: #0ff; 
        }
        
        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 0 15px cyan;
        }
        
        .modern-input, .modern-textarea { 
            width: 100%; 
            padding: 0.9rem 1.5rem; 
            margin: 0.8rem 0; 
            background: rgba(20,30,55,0.5); 
            border: 1px solid rgba(0,255,200,0.6); 
            border-radius: 60px; 
            color: white; 
            font-family: 'Cairo', sans-serif;
        }
        
        .services-grid { 
            display: grid; 
            grid-template-columns: repeat(auto-fill, minmax(280px,1fr)); 
            gap: 1.8rem; 
            margin-top: 2rem; 
        }
        
        .status-badge { 
            display: inline-block; 
            padding: 0.2rem 1rem; 
            border-radius: 30px; 
            font-size: 0.75rem; 
            font-weight: bold; 
        }
        
        .status-pending { background: #f0b400; color: #1e1a00; }
        .status-progress { background: #0a6eff; color: white; }
        .status-completed { background: #00cc88; color: #002b1a; }
        .status-cancelled { background: #aa2e4e; color: white; }
        
        .order-item { 
            border-bottom: 1px solid cyan; 
            padding: 1rem; 
            margin-bottom: 0.5rem; 
        }
        
        .footer-social { 
            margin-top: 3rem; 
            background: rgba(0,0,0,0.7); 
            backdrop-filter: blur(12px); 
            border-radius: 2rem; 
            padding: 2rem; 
            text-align: center; 
        }
        
        .developers-section { 
            display: flex; 
            justify-content: center; 
            gap: 2rem; 
            flex-wrap: wrap; 
            margin: 1rem 0; 
        }
        
        .dev-card { 
            display: flex; 
            align-items: center; 
            gap: 0.8rem; 
            background: rgba(0,20,40,0.6); 
            padding: 0.6rem 1.8rem; 
            border-radius: 3rem; 
            border: 1px solid rgba(0,255,200,0.5); 
        }
        
        .fading-star { 
            animation: starFade 1.8s infinite ease-in-out; 
        }
        
        @keyframes starFade { 
            0% { opacity: 0.2; transform: scale(0.8);}
            50% { opacity: 1; transform: scale(1.3);}
            100% { opacity: 0.2; transform: scale(0.8);}
        }
        
        @media (max-width: 780px) { 
            .container { padding: 1rem; } 
            nav { flex-direction: column; gap: 1rem; } 
        }
        
        .info-block {
            background: rgba(5, 10, 25, 0.7);
            border-radius: 1.8rem;
            padding: 1.8rem;
            margin-top: 2rem;
            border: 1px solid rgba(0, 255, 255, 0.2);
        }
        
        .social-icons {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 1rem;
        }
        
        .social-icons a {
            color: #0ff;
            font-size: 1.8rem;
            transition: 0.2s;
        }
        
        .social-icons a:hover {
            transform: scale(1.2);
            color: white;
        }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>

<!-- Auth Modal -->
<div id="authModal" class="auth-overlay">
    <div class="close-auth" id="closeAuthBtn">✕</div>
    <div class="auth-card">
        <h3><i class="fas fa-car"></i> الحقني</h3>
        <div class="auth-toggle">
            <button id="loginTabBtn" class="active">تسجيل الدخول</button>
            <button id="signupTabBtn">إنشاء حساب</button>
        </div>
        <form id="authForm">
            <input type="email" id="authEmail" placeholder="البريد الإلكتروني" class="auth-input" required autocomplete="email">
            <input type="password" id="authPassword" placeholder="كلمة المرور (6 أحرف على الأقل)" class="auth-input" required autocomplete="current-password">
            <button type="submit" id="authSubmitBtn" class="auth-btn">دخول</button>
        </form>
        <p id="authMessage" style="margin-top: 1rem; color: #ffaa88; font-size: 0.8rem;"></p>
    </div>
</div>

<div class="container">
    <nav>
        <div class="logo glow-text"><i class="fas fa-car-crash"></i> الحقني</div>
        <div style="display: flex; gap: 1rem; align-items: center;">
            <div id="userStatus" class="user-info-bar" style="display: none;">
                <i class="fas fa-user-circle"></i> 
                <span id="userEmailDisplay"></span>
                <button id="logoutNavBtn" class="logout-btn">تسجيل خروج</button>
            </div>
            <div class="nav-links" id="navLinks">
                <a data-page="home" class="active">🏠 الرئيسية</a>
                <a data-page="services">🛠️ الخدمات</a>
                <a data-page="request">📢 طلب مساعدة</a>
                <a data-page="myorders">📋 طلباتي</a>
                <a data-page="features">✨ الميزات</a>
                <a data-page="faq">❓ الأسئلة</a>
                <a data-page="contact">📞 تواصل</a>
            </div>
        </div>
    </nav>

    <!-- HOME PAGE -->
    <div id="home" class="page active-page">
        <h2 class="glow-text">⭐ مرحباً بك في الحقني</h2>
        <p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة، خدمات متكاملة.</p>
        <div class="services-grid">
            <div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div>
            <div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نوصل لك الوقود أينما كنت.</p></div>
            <div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة.</p></div>
            <div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك.</p></div>
        </div>
        <div style="margin-top:2rem;text-align:center;">
            <button class="btn" id="quickRequestBtnHome">📱 اطلب المساعدة الآن</button>
        </div>
        <div class="info-block">
            <h3><i class="fas fa-lightbulb"></i> فكرة الموقع ورؤيته</h3>
            <p>"الحقني" منصة جزائرية ذكية تربط السائقين بأسرع مزودي خدمات الطوارئ على الطريق. نسعى لتقديم تجربة فريدة وسريعة للمساعدة.</p>
        </div>
    </div>

    <!-- SERVICES PAGE -->
    <div id="services" class="page">
        <h2 class="glow-text">🚛 جميع الخدمات</h2>
        <div class="services-grid">
            <div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3><p>ميكانيكي محترف يصل إلى موقعك خلال دقائق.</p></div>
            <div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3><p>زيت محرك, ناقل حركة حسب الطلب.</p></div>
            <div class="card"><i class="fas fa-charging-station"></i><h3>توصيل الوقود</h3><p>بنزين، ديزل، غاز.</p></div>
            <div class="card"><i class="fas fa-car-battery"></i><h3>بطارية وقطع غيار</h3><p>توصيل بطاريات وقطع غيار أصلية.</p></div>
            <div class="card"><i class="fas fa-map-marked-alt"></i><h3>توجيه إلى ورشات</h3><p>أقرب ورشة تصليح معتمدة.</p></div>
            <div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3><p>سيارة ديبناج مجهزة لسحب جميع أنواع المركبات.</p></div>
        </div>
    </div>

    <!-- REQUEST PAGE -->
    <div id="request" class="page">
        <h2 class="glow-text">📢 طلب مساعدة فورية</h2>
        <div class="card" style="max-width:700px; margin:1rem auto;">
            <form id="helpRequestForm">
                <label>نوع الخدمة *</label>
                <select id="serviceType" required class="modern-input">
                    <option value="ميكانيكي متنقل">🔧 ميكانيكي متنقل</option>
                    <option value="توصيل وقود">⛽ توصيل وقود</option>
                    <option value="توصيل زيوت">🛢️ توصيل زيوت</option>
                    <option value="قطع غيار">⚙️ قطع غيار</option>
                    <option value="ديبناج (سحب)">🚚 ديبناج / سحب</option>
                    <option value="توجيه إلى ورشة">🗺️ توجيه إلى ورشة</option>
                </select>
                <label>وصف المشكلة (اختياري)</label>
                <textarea rows="2" id="problemDesc" placeholder="مثال: السيارة لا تدور، صوت غريب..." class="modern-textarea"></textarea>
                <label>رقم هاتفك *</label>
                <input type="tel" id="phoneReq" placeholder="05xxxxxxxx" required class="modern-input">
                <button type="button" id="getLocationBtn" class="btn btn-outline" style="margin:0.5rem 0; width:100%;">📍 تحديد موقعي تلقائي</button>
                <input type="text" id="locationLink" placeholder="رابط الخريطة أو العنوان" class="modern-input">
                <button type="submit" class="btn" style="width:100%; margin-top:1rem;">✨ إرسال الطلب ✨</button>
            </form>
            <p class="glow-text" style="text-align:center; margin-top:1rem;">⚡ هز هاتفك للإبلاغ السريع</p>
        </div>
    </div>

    <!-- MY ORDERS PAGE -->
    <div id="myorders" class="page">
        <h2 class="glow-text">📋 طلباتي</h2>
        <div id="ordersContainer" class="order-list"><p style="text-align:center;">✨ سيتم عرض طلباتك هنا بعد تسجيل الدخول ✨</p></div>
        <button id="refreshOrdersBtn" class="btn btn-outline" style="margin-top:1rem;">🔄 تحديث الطلبات</button>
    </div>

    <!-- FEATURES PAGE -->
    <div id="features" class="page">
        <h2 class="glow-text">💎 مميزات التطبيق</h2>
        <div class="services-grid">
            <div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف للتبليغ</h3><p>هز جهازك لفتح طلب مساعدة بسرعة.</p></div>
            <div class="card"><i class="fas fa-moon"></i><h3>وضع ليلي</h3><p>واجهة مريحة مع نجوم متلألئة.</p></div>
            <div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3><p>حالة الطلب: انتظار، تنفيذ، مكتمل.</p></div>
            <div class="card"><i class="fas fa-map-pin"></i><h3>GPS دقيق</h3><p>نسخ رابط موقع Google Maps.</p></div>
        </div>
    </div>

    <!-- FAQ PAGE -->
    <div id="faq" class="page">
        <h2 class="glow-text">❓ الأسئلة الشائعة</h2>
        <div class="services-grid">
            <div class="card"><h3>❓ كيف أطلب المساعدة؟</h3><p>اختر الخدمة من صفحة الطلب، حدد موقعك، ثم أرسل الطلب.</p></div>
            <div class="card"><h3>⏱️ كم سرعة الاستجابة؟</h3><p>فريقنا يستجيب خلال 15-30 دقيقة حسب الموقع.</p></div>
            <div class="card"><h3>💰 هل التطبيق مجاني؟</h3><p>نعم، جميع الخدمات الأساسية مجانية.</p></div>
            <div class="card"><h3>📱 كيف أتابع طلبي؟</h3><p>من صفحة "طلباتي" تجد كل التفاصيل.</p></div>
        </div>
    </div>

    <!-- CONTACT PAGE -->
    <div id="contact" class="page">
        <h2 class="glow-text">📞 تواصل مع فريق الحقني</h2>
        <div class="card" style="max-width:700px; margin:1rem auto;">
            <p><i class="fas fa-envelope"></i> البريد الإلكتروني: support@alhaqni.com</p>
            <p><i class="fas fa-phone-alt"></i> الخط الساخن: 1555</p>
            <p><i class="fab fa-whatsapp"></i> واتساب: +213 789 456</p>
            
            <div class="developers-section">
                <div class="dev-card">
                    <span class="fading-star">⭐</span>
                    <i class="fas fa-user-astronaut"></i>
                    <span class="dev-name">دماني نعيمة</span>
                </div>
                <div class="dev-card">
                    <span class="fading-star">⭐</span>
                    <i class="fas fa-user-astronaut"></i>
                    <span class="dev-name">بلعدل فاطيمة</span>
                </div>
            </div>
            
            <h3 style="margin-top:1rem;">الإبلاغ عن مشكلة أو اقتراح</h3>
            <form id="reportIssue">
                <textarea rows="3" placeholder="تفاصيل المشكلة أو الاقتراح..." id="reportMsg" class="modern-textarea" required></textarea>
                <button type="submit" class="btn" style="width:100%;">إرسال التبليغ 🌟</button>
            </form>
        </div>
    </div>

    <div class="footer-social">
        <div class="social-icons">
            <a href="#"><i class="fab fa-facebook-f"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fab fa-linkedin-in"></i></a>
        </div>
        <p>© 2025 الحقني — مساعدة الطريق بلا حدود | تصميم فضائي احترافي</p>
    </div>
</div>

<script>
    // Supabase Configuration
    const SUPABASE_URL = "https://mpbnwlzlxnqkhugdxmtb.supabase.co";
    const SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im1wYm53bHpseG5xa2h1Z2R4bXRiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzc1NTE4MjEsImV4cCI6MjA5MzEyNzgyMX0.l5GJ4Wiol38evG7GSX8GzENwyC_tKWd0-P4Y1gZ9kyI";
    
    const supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    
    let currentUser = null;
    let userOrders = [];

    // DOM Elements
    const authModal = document.getElementById('authModal');
    const loginTab = document.getElementById('loginTabBtn');
    const signupTab = document.getElementById('signupTabBtn');
    const authSubmitBtn = document.getElementById('authSubmitBtn');
    const authForm = document.getElementById('authForm');
    const authEmail = document.getElementById('authEmail');
    const authPassword = document.getElementById('authPassword');
    const authMessage = document.getElementById('authMessage');
    const userStatusDiv = document.getElementById('userStatus');
    const userEmailSpan = document.getElementById('userEmailDisplay');
    const logoutBtn = document.getElementById('logoutNavBtn');
    const closeAuthBtn = document.getElementById('closeAuthBtn');
    
    let currentMode = 'login';

    function updateAuthButtonText() {
        authSubmitBtn.textContent = currentMode === 'login' ? 'تسجيل الدخول' : 'إنشاء حساب';
    }

    function showAuthModal() {
        authModal.classList.add('active');
        authMessage.textContent = '';
        authEmail.value = '';
        authPassword.value = '';
    }

    function hideAuthModal() {
        authModal.classList.remove('active');
    }

    // Check if user is logged in
    async function checkUserSession() {
        const { data: { session }, error } = await supabase.auth.getSession();
        if (session && session.user) {
            currentUser = session.user;
            userEmailSpan.textContent = currentUser.email;
            userStatusDiv.style.display = 'flex';
            hideAuthModal();
            await loadUserOrders();
            renderOrders();
        } else {
            currentUser = null;
            userStatusDiv.style.display = 'none';
            showAuthModal();
        }
    }

    // Load orders from Supabase
    async function loadUserOrders() {
        if (!currentUser) return;
        
        const { data, error } = await supabase
            .from('help_orders')
            .select('*')
            .eq('user_id', currentUser.id)
            .order('created_at', { ascending: false });
        
        if (error) {
            console.error('Error loading orders:', error);
            userOrders = [];
        } else {
            userOrders = data || [];
        }
        renderOrders();
    }

    // Add new order to Supabase
    async function addOrder(service, phone, location, description) {
        if (!currentUser) {
            alert('الرجاء تسجيل الدخول أولاً');
            showAuthModal();
            return false;
        }
        
        const newOrder = {
            user_id: currentUser.id,
            service: service,
            phone: phone,
            location: location || 'لم يتم تحديد الموقع',
            description: description || '',
            status: 'pending',
            created_at: new Date().toISOString()
        };
        
        const { data, error } = await supabase
            .from('help_orders')
            .insert([newOrder])
            .select();
        
        if (error) {
            console.error('Error adding order:', error);
            alert('حدث خطأ في إرسال الطلب');
            return false;
        }
        
        await loadUserOrders();
        return true;
    }

    // Cancel order
    window.cancelOrder = async function(orderId) {
        const order = userOrders.find(o => o.id === orderId);
        if (!order || order.status === 'completed' || order.status === 'cancelled') {
            alert('لا يمكن إلغاء هذا الطلب');
            return;
        }
        
        const { error } = await supabase
            .from('help_orders')
            .update({ status: 'cancelled' })
            .eq('id', orderId)
            .eq('user_id', currentUser.id);
        
        if (error) {
            alert('حدث خطأ في إلغاء الطلب');
        } else {
            await loadUserOrders();
            alert('تم إلغاء الطلب بنجاح');
        }
    };

    // Render orders in UI
    function renderOrders() {
        const container = document.getElementById('ordersContainer');
        if (!container) return;
        
        if (!currentUser || userOrders.length === 0) {
            container.innerHTML = '<p style="text-align:center;">✨ لا توجد طلبات بعد. قم بتقديم طلب جديد ✨</p>';
            return;
        }
        
        container.innerHTML = '';
        userOrders.forEach(order => {
            let statusClass = '';
            let statusText = '';
            
            switch(order.status) {
                case 'pending': statusClass = 'status-pending'; statusText = 'قيد الانتظار'; break;
                case 'in_progress': statusClass = 'status-progress'; statusText = 'قيد التنفيذ'; break;
                case 'completed': statusClass = 'status-completed'; statusText = 'مكتمل'; break;
                case 'cancelled': statusClass = 'status-cancelled'; statusText = 'ملغي'; break;
                default: statusClass = 'status-pending'; statusText = 'قيد الانتظار';
            }
            
            const div = document.createElement('div');
            div.className = 'order-item';
            div.innerHTML = `
                <strong><i class="fas fa-concierge-bell"></i> ${order.service}</strong><br>
                📞 ${order.phone} &nbsp;| 📍 ${order.location || 'موقع غير محدد'}<br>
                📝 ${order.description || 'لا يوجد وصف'}<br>
                <span class="status-badge ${statusClass}">${statusText}</span>
                <small style="float:left;">${new Date(order.created_at).toLocaleString('ar-DZ')}</small>
                <div style="clear:both"></div>
                ${order.status !== 'completed' && order.status !== 'cancelled' ? 
                    `<button class="btn-outline" style="margin-top:6px; font-size:0.7rem;" onclick="cancelOrder('${order.id}')">إلغاء الطلب</button>` : ''}
            `;
            container.appendChild(div);
        });
    }

    // Handle login/signup
    async function handleAuthSubmit(e) {
        e.preventDefault();
        const email = authEmail.value.trim();
        const password = authPassword.value;
        
        if (!email || !password) {
            authMessage.textContent = 'يرجى ملء جميع الحقول';
            return;
        }
        
        if (currentMode === 'signup' && password.length < 6) {
            authMessage.textContent = 'كلمة المرور يجب أن تكون 6 أحرف على الأقل';
            return;
        }
        
        authMessage.textContent = 'جاري المعالجة...';
        
        try {
            if (currentMode === 'login') {
                const { data, error } = await supabase.auth.signInWithPassword({ email, password });
                if (error) throw error;
                currentUser = data.user;
                userEmailSpan.textContent = currentUser.email;
                userStatusDiv.style.display = 'flex';
                hideAuthModal();
                await loadUserOrders();
                alert(`مرحباً بك ${currentUser.email}`);
            } else {
                const { data, error } = await supabase.auth.signUp({ email, password });
                if (error) throw error;
                if (data.user) {
                    authMessage.textContent = 'تم إنشاء الحساب بنجاح! يمكنك الآن تسجيل الدخول.';
                    currentMode = 'login';
                    updateAuthButtonText();
                    loginTab.classList.add('active');
                    signupTab.classList.remove('active');
                    authPassword.value = '';
                }
            }
        } catch (err) {
            authMessage.textContent = err.message;
        }
    }

    // Logout
    async function logout() {
        await supabase.auth.signOut();
        currentUser = null;
        userOrders = [];
        userStatusDiv.style.display = 'none';
        renderOrders();
        showAuthModal();
        alert('تم تسجيل الخروج بنجاح');
    }

    // Navigation
    function showPage(pageId) {
        document.querySelectorAll('.page').forEach(page => {
            page.classList.remove('active-page');
        });
        document.getElementById(pageId).classList.add('active-page');
        
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.classList.remove('active');
            if (link.getAttribute('data-page') === pageId) {
                link.classList.add('active');
            }
        });
        
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Event Listeners
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const page = link.getAttribute('data-page');
            if (page) showPage(page);
        });
    });
    
    document.getElementById('quickRequestBtnHome')?.addEventListener('click', () => showPage('request'));
    document.getElementById('refreshOrdersBtn')?.addEventListener('click', async () => {
        if (currentUser) {
            await loadUserOrders();
        } else {
            alert('الرجاء تسجيل الدخول أولاً');
            showAuthModal();
        }
    });
    
    // Help request form
    document.getElementById('helpRequestForm')?.addEventListener('submit', async (e) => {
        e.preventDefault();
        if (!currentUser) {
            alert('الرجاء تسجيل الدخول أولاً');
            showAuthModal();
            return;
        }
        
        const service = document.getElementById('serviceType').value;
        const phone = document.getElementById('phoneReq').value;
        const location = document.getElementById('locationLink').value;
        const description = document.getElementById('problemDesc').value;
        
        if (!phone) {
            alert('الرجاء إدخال رقم الهاتف');
            return;
        }
        
        const success = await addOrder(service, phone, location, description);
        if (success) {
            alert('✅ تم إرسال الطلب بنجاح!');
            document.getElementById('helpRequestForm').reset();
            showPage('myorders');
        }
    });
    
    // Get location
    document.getElementById('getLocationBtn')?.addEventListener('click', () => {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(
                (position) => {
                    const mapsLink = `https://www.google.com/maps?q=${position.coords.latitude},${position.coords.longitude}`;
                    document.getElementById('locationLink').value = mapsLink;
                    alert('تم تحديد موقعك بنجاح');
                },
                () => {
                    alert('تعذر تحديد الموقع');
                }
            );
        } else {
            alert('المتصفح لا يدعم تحديد الموقع');
        }
    });
    
    // Report issue
    document.getElementById('reportIssue')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const msg = document.getElementById('reportMsg').value;
        if (msg.trim()) {
            alert('شكراً لك، تم استلام بلاغك وسنقوم بمراجعته قريباً');
            document.getElementById('reportIssue').reset();
        }
    });
    
    // Auth tabs
    loginTab.addEventListener('click', () => {
        currentMode = 'login';
        updateAuthButtonText();
        loginTab.classList.add('active');
        signupTab.classList.remove('active');
        authMessage.textContent = '';
    });
    
    signupTab.addEventListener('click', () => {
        currentMode = 'signup';
        updateAuthButtonText();
        signupTab.classList.add('active');
        loginTab.classList.remove('active');
        authMessage.textContent = '';
    });
    
    authForm.addEventListener('submit', handleAuthSubmit);
    logoutBtn.addEventListener('click', logout);
    closeAuthBtn.addEventListener('click', hideAuthModal);
    
    // Generate stars
    function generateStars() {
        const starsDiv = document.getElementById('starsContainer');
        starsDiv.innerHTML = '';
        for (let i = 0; i < 200; i++) {
            const star = document.createElement('div');
            star.classList.add('star');
            const size = Math.random() * 3 + 1;
            star.style.width = size + 'px';
            star.style.height = size + 'px';
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            star.style.animationDuration = (8 + Math.random() * 15) + 's';
            star.style.animationDelay = Math.random() * 10 + 's';
            starsDiv.appendChild(star);
        }
    }
    
    generateStars();
    checkUserSession();
</script>
</body>
</html>
