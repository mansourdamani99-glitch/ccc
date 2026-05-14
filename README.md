<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - الفضاء الذكي مع تسجيل الدخول</title>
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

        /* Stars background dynamic */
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
        @keyframes twinkle {
            0% { opacity: 0.2; transform: scale(1);}
            100% { opacity: 1; transform: scale(1.3);}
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
            box-shadow: 0 0 20px rgba(0,180,220,0.2);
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
        }
        .nav-links a:hover, .nav-links a.active { background: rgba(0, 255, 255, 0.2); text-shadow: 0 0 6px cyan; box-shadow: 0 0 10px rgba(0,255,255,0.4); }
        
        /* Auth modal / page style */
        .auth-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.85);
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
            background: rgba(10, 20, 35, 0.95);
            border: 1px solid rgba(0,255,255,0.6);
            border-radius: 2rem;
            padding: 2rem;
            width: 90%;
            max-width: 450px;
            box-shadow: 0 0 40px cyan;
            backdrop-filter: blur(8px);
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
            padding: 0.5rem 1rem;
            border-radius: 40px;
            cursor: pointer;
            color: #ccc;
            transition: 0.2s;
        }
        .auth-toggle button.active {
            background: #0ff;
            color: #000;
            box-shadow: 0 0 12px cyan;
        }
        .auth-input {
            width: 100%;
            padding: 0.8rem 1rem;
            margin: 0.8rem 0;
            background: rgba(20,30,55,0.7);
            border: 1px solid #0ff;
            border-radius: 60px;
            color: white;
            font-family: 'Cairo', sans-serif;
            outline: none;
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
        .auth-btn:hover { background: #00d4ff; transform: scale(1.01); box-shadow: 0 0 15px cyan; }
        .close-auth {
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 2rem;
            cursor: pointer;
            color: #0ff;
        }
        .user-info-bar {
            background: rgba(0,255,255,0.15);
            border-radius: 40px;
            padding: 0.3rem 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .logout-btn {
            background: none;
            border: 1px solid #ff6666;
            padding: 0.3rem 0.8rem;
            border-radius: 30px;
            color: #ffaaaa;
            cursor: pointer;
        }
        .page { display: none; animation: fadeSlide 0.5s ease-out; background: rgba(8,12,25,0.55); backdrop-filter: blur(2px); border-radius: 2rem; padding: 2rem; margin-top: 1rem; border: 1px solid rgba(0,255,255,0.25); }
        .active-page { display: block; }
        @keyframes fadeSlide { from { opacity: 0; transform: translateY(15px);} to { opacity: 1; transform: translateY(0);} }
        .card { background: rgba(0,0,0,0.65); backdrop-filter: blur(5px); border-radius: 1.5rem; padding: 1.5rem; transition: 0.25s; border: 1px solid rgba(0,255,255,0.3); }
        .btn { background: linear-gradient(95deg, #00b8b0, #0088aa); border: none; padding: 0.7rem 1.4rem; border-radius: 2rem; font-family: 'Cairo', sans-serif; font-weight: bold; color: white; cursor: pointer; transition: 0.2s; }
        .btn-outline { background: transparent; border: 1px solid #0ff; color: #0ff; }
        .modern-input, .modern-textarea { width: 100%; padding: 0.9rem 1.5rem; margin: 0.8rem 0; background: rgba(20,30,55,0.5); border: 1px solid rgba(0,255,200,0.6); border-radius: 60px; color: white; }
        .services-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px,1fr)); gap: 1.8rem; margin-top: 2rem; }
        .benefits-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px,1fr)); gap: 1.8rem; }
        .status-badge { display: inline-block; padding: 0.2rem 1rem; border-radius: 30px; font-size: 0.75rem; font-weight: bold; }
        .status-pending { background: #f0b400; color: #1e1a00; }
        .status-progress { background: #0a6eff; color: white; }
        .status-completed { background: #00cc88; color: #002b1a; }
        .order-item { border-bottom: 1px solid cyan; padding: 1rem; margin-bottom: 0.5rem; }
        .footer-social { margin-top: 3rem; background: rgba(0,0,0,0.7); backdrop-filter: blur(12px); border-radius: 2rem; padding: 2rem; text-align: center; }
        .developers-section { display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap; margin: 1rem 0; }
        .dev-card { display: flex; align-items: center; gap: 0.8rem; background: rgba(0,20,40,0.6); padding: 0.6rem 1.8rem; border-radius: 3rem; border: 1px solid rgba(0,255,200,0.5); }
        .fading-star { animation: starFade 1.8s infinite ease-in-out; }
        @keyframes starFade { 0% { opacity: 0.2; transform: scale(0.8);} 50% { opacity: 1; transform: scale(1.3);} 100% { opacity: 0.2; transform: scale(0.8);} }
        @media (max-width: 780px) { .container { padding: 1rem; } nav { flex-direction: column; } }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>

<!-- Auth Modal (Login / Signup) -->
<div id="authModal" class="auth-overlay">
    <div class="close-auth" id="closeAuthBtn">&times;</div>
    <div class="auth-card">
        <h3><i class="fas fa-user-astronaut"></i> الحقني</h3>
        <div class="auth-toggle">
            <button id="loginTabBtn" class="active">تسجيل الدخول</button>
            <button id="signupTabBtn">إنشاء حساب</button>
        </div>
        <form id="authForm">
            <input type="email" id="authEmail" placeholder="البريد الإلكتروني" class="auth-input" required>
            <input type="password" id="authPassword" placeholder="كلمة المرور (6 أحرف على الأقل)" class="auth-input" required>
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
                <i class="fas fa-user-circle"></i> <span id="userEmailDisplay"></span>
                <button id="logoutNavBtn" class="logout-btn">تسجيل خروج</button>
            </div>
            <div class="nav-links" id="navLinks">
                <a href="#" data-page="home" class="active">🏠 الرئيسية</a>
                <a href="#" data-page="services">🛠️ الخدمات</a>
                <a href="#" data-page="request">📢 طلب مساعدة</a>
                <a href="#" data-page="myorders">📋 طلباتي</a>
                <a href="#" data-page="features">✨ الميزات</a>
                <a href="#" data-page="faq">❓ الأسئلة</a>
                <a href="#" data-page="contact">📞 تواصل</a>
            </div>
        </div>
    </nav>

    <!-- الصفحات الموجودة مسبقاً (home, services, request, myorders, features, faq, contact) -->
    <div id="home" class="page active-page"><h2 class="glow-text">⭐ مرحباً بك في الحقني</h2><p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة، خدمات متكاملة.</p><div class="services-grid" style="margin-top:2rem;"><div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div><div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نوصل لك الوقود أينما كنت.</p></div><div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة.</p></div><div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك.</p></div></div><button class="btn" id="quickRequestBtnHome">📱 اطلب المساعدة الآن</button><div class="extra-sections"><div class="info-block"><h3>فكرة الموقع ورؤيته</h3><p>“الحقني” منصة جزائرية ذكية تربط السائقين بأسرع مزودي خدمات الطوارئ على الطريق.</p></div></div></div>
    <div id="services" class="page"><h2 class="glow-text">🚛 جميع الخدمات</h2><div class="services-grid"><div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3><p>ميكانيكي محترف يصل إلى موقعك خلال دقائق.</p></div><div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3><p>زيت محرك, ناقل حركة حسب الطلب.</p></div><div class="card"><i class="fas fa-charging-station"></i><h3>توصيل الوقود</h3><p>بنزين، ديزل، غاز.</p></div><div class="card"><i class="fas fa-car-battery"></i><h3>بطارية وقطع غيار</h3></div><div class="card"><i class="fas fa-map-marked-alt"></i><h3>توجيه إلى ورشات</h3></div><div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3></div></div></div>
    <div id="request" class="page"><h2 class="glow-text">📢 طلب مساعدة فورية</h2><div class="card" style="max-width:700px; margin:1rem auto;"><form id="helpRequestForm"><select id="serviceType" required class="modern-input"><option value="ميكانيكي متنقل">🔧 ميكانيكي متنقل</option><option value="توصيل وقود">⛽ توصيل وقود</option><option value="توصيل زيوت">🛢️ توصيل زيوت</option><option value="قطع غيار">⚙️ قطع غيار</option><option value="ديبناج (سحب)">🚚 ديبناج / سحب</option><option value="توجيه إلى ورشة">🗺️ توجيه إلى ورشة</option></select><textarea rows="2" id="problemDesc" placeholder="وصف المشكلة" class="modern-textarea"></textarea><input type="tel" id="phoneReq" placeholder="رقم هاتفك *" required class="modern-input"><button type="button" id="getLocationBtn" class="btn btn-outline" style="margin:0.5rem 0;"><i class="fas fa-location-dot"></i> تحديد موقعي تلقائي</button><input type="text" id="locationLink" placeholder="رابط الخريطة أو العنوان" class="modern-input"><button type="submit" class="btn" style="width:100%;">إرسال الطلب ✨</button></form><p class="glow-text" style="text-align:center;">⚡ هز هاتفك للإبلاغ السريع</p></div></div>
    <div id="myorders" class="page"><h2 class="glow-text">📋 طلباتي</h2><div id="ordersContainer" class="order-list"><p>سيتم عرض طلباتك هنا</p></div><button id="refreshOrdersBtn" class="btn btn-outline">🔄 تحديث الطلبات</button></div>
    <div id="features" class="page"><h2 class="glow-text">💎 مميزات التطبيق</h2><div class="features-grid"><div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف للتبليغ</h3></div><div class="card"><i class="fas fa-moon"></i><h3>وضع ليلي / نجمي</h3></div><div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3></div></div></div>
    <div id="faq" class="page"><h2 class="glow-text">❓ الأسئلة الشائعة</h2><div class="faq-grid"><div class="card"><h3>كيف أطلب المساعدة؟</h3><p>اختر الخدمة من صفحة الطلب</p></div></div></div>
    <div id="contact" class="page"><h2 class="glow-text">📞 تواصل مع فريق الحقني</h2><div class="card"><p>البريد الإلكتروني: support@alhaqni.com</p><div class="developers-section"><div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">دماني نعيمة</span></div><div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">بلعدل فاطيمة</span></div></div><form id="reportIssue"><textarea rows="3" placeholder="تفاصيل المشكلة" id="reportMsg" class="modern-textarea" required></textarea><button type="submit" class="btn">إرسال التبليغ 🌟</button></form></div></div>
    <div class="footer-social"><div class="social-icons"><a href="#"><i class="fab fa-facebook-f"></i></a><a href="#"><i class="fab fa-instagram"></i></a></div><p>© 2025 الحقني — مساعدة الطريق بلا حدود</p></div>
</div>

<script>
    // ------------------------- SUPABASE CONFIG ---------------------------------
    const SUPABASE_URL = "https://mpbnwlzlxnqkhugdxmtb.supabase.co";
    const SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im1wYm53bHpseG5xa2h1Z2R4bXRiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzc1NTE4MjEsImV4cCI6MjA5MzEyNzgyMX0.l5GJ4Wiol38evG7GSX8GzENwyC_tKWd0-P4Y1gZ9kyI";
    const supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    // Auth state & UI
    let currentUser = null;

    // DOM elements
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
    const logoutNavBtn = document.getElementById('logoutNavBtn');
    let currentMode = 'login'; // 'login' or 'signup'

    // Helper: Show auth modal and reset
    function showAuthModal() {
        authModal.classList.add('active');
        authMessage.innerText = '';
        authEmail.value = '';
        authPassword.value = '';
        currentMode = 'login';
        updateAuthButtonText();
        loginTab.classList.add('active');
        signupTab.classList.remove('active');
    }
    function hideAuthModal() { authModal.classList.remove('active'); }
    function updateAuthButtonText() {
        authSubmitBtn.innerText = currentMode === 'login' ? 'تسجيل الدخول' : 'إنشاء حساب';
    }
    // Check session on load
    async function checkSession() {
        const { data: { session }, error } = await supabase.auth.getSession();
        if (session?.user) {
            currentUser = session.user;
            userEmailSpan.innerText = currentUser.email;
            userStatusDiv.style.display = 'flex';
            hideAuthModal();
        } else {
            currentUser = null;
            userStatusDiv.style.display = 'none';
            showAuthModal();
        }
    }
    // Logout function
    async function logoutUser() {
        await supabase.auth.signOut();
        currentUser = null;
        userStatusDiv.style.display = 'none';
        showAuthModal();
        // reset orders from local storage? optional but we clear local session orders or keep but we also render
        renderOrders(); // re-render orders (likely empty)
        alert("تم تسجيل الخروج بنجاح");
    }
    // Handle auth form submit (login/signup)
    async function handleAuthSubmit(e) {
        e.preventDefault();
        const email = authEmail.value.trim();
        const password = authPassword.value;
        if (!email || !password) { authMessage.innerText = "يرجى ملء جميع الحقول"; return; }
        if (currentMode === 'signup' && password.length < 6) { authMessage.innerText = "كلمة المرور يجب أن تكون 6 أحرف على الأقل"; return; }
        authMessage.innerText = "جاري المعالجة...";
        try {
            if (currentMode === 'login') {
                const { data, error } = await supabase.auth.signInWithPassword({ email, password });
                if (error) throw error;
                currentUser = data.user;
                userEmailSpan.innerText = currentUser.email;
                userStatusDiv.style.display = 'flex';
                hideAuthModal();
                // load user's orders from Supabase after login
                await loadUserOrdersFromSupabase();
                renderOrders();
                alert(`مرحباً ${currentUser.email}`);
            } else {
                const { data, error } = await supabase.auth.signUp({ email, password });
                if (error) throw error;
                if (data.user) {
                    authMessage.innerText = "تم إنشاء الحساب! يمكنك الآن تسجيل الدخول.";
                    currentMode = 'login';
                    updateAuthButtonText();
                    loginTab.classList.add('active');
                    signupTab.classList.remove('active');
                    authPassword.value = '';
                } else {
                    authMessage.innerText = "حدث خطأ أثناء التسجيل";
                }
            }
        } catch (err) {
            authMessage.innerText = err.message;
        }
    }

    // ----- Supabase Orders Integration -----
    // We'll store orders in a table "help_orders" with columns: id, user_id, service, phone, location, description, status, timestamp
    // For existing local orders, we will migrate / sync after login: send to supabase.
    let userOrders = []; // store orders for current user

    async function loadUserOrdersFromSupabase() {
        if (!currentUser) return;
        const { data, error } = await supabase
            .from('help_orders')
            .select('*')
            .eq('user_id', currentUser.id)
            .order('created_at', { ascending: false });
        if (error) {
            console.error("Error loading orders:", error);
            // if table doesn't exist, we may create it manually, but assume exists. For demo, we skip.
            userOrders = [];
        } else {
            userOrders = data.map(row => ({
                id: row.id,
                service: row.service,
                phone: row.phone,
                location: row.location,
                description: row.description,
                status: row.status,
                timestamp: row.created_at
            }));
        }
        renderOrders();
    }

    async function addOrderToSupabase(order) {
        if (!currentUser) return null;
        const { data, error } = await supabase
            .from('help_orders')
            .insert([{
                user_id: currentUser.id,
                service: order.service,
                phone: order.phone,
                location: order.location,
                description: order.description,
                status: order.status || 'pending',
                created_at: new Date().toISOString()
            }])
            .select();
        if (error) {
            console.error("Error inserting order:", error);
            alert("فشل حفظ الطلب في قاعدة البيانات، لكن تم حفظه محلياً مؤقتاً");
            return null;
        }
        return data[0];
    }

    async function updateOrderStatusInSupabase(orderId, newStatus) {
        if (!currentUser) return;
        await supabase.from('help_orders').update({ status: newStatus }).eq('id', orderId).eq('user_id', currentUser.id);
    }

    async function deleteOrderFromSupabase(orderId) {
        if (!currentUser) return;
        await supabase.from('help_orders').delete().eq('id', orderId).eq('user_id', currentUser.id);
    }

    // Global orders render (syncs with userOrders array)
    function renderOrders() {
        const container = document.getElementById('ordersContainer');
        if (!container) return;
        if (!currentUser || userOrders.length === 0) {
            container.innerHTML = '<p style="text-align:center;">✨ لا توجد طلبات بعد. قم بتقديم طلب جديد ✨</p>';
            return;
        }
        container.innerHTML = '';
        userOrders.slice().forEach(order => {
            let statusClass = '';
            if(order.status === 'pending') statusClass = 'status-pending';
            else if(order.status === 'in_progress') statusClass = 'status-progress';
            else if(order.status === 'completed') statusClass = 'status-completed';
            else if(order.status === 'cancelled') statusClass = 'status-cancelled';
            let statusText = {pending:'قيد الانتظار', in_progress:'قيد التنفيذ', completed:'مكتمل', cancelled:'ملغي'}[order.status] || 'قيد الانتظار';
            const div = document.createElement('div');
            div.className = 'order-item';
            div.innerHTML = `
                <strong><i class="fas fa-concierge-bell"></i> ${order.service}</strong><br>
                📞 ${order.phone} &nbsp;| 📍 ${order.location || 'موقع غير محدد'}<br>
                📝 ${order.description || 'لا يوجد وصف'}<br>
                <span class="status-badge ${statusClass}">${statusText}</span>
                <small style="float:left;">${new Date(order.timestamp).toLocaleString('ar-DZ')}</small>
                <div style="clear:both"></div>
                <button class="btn-outline" style="margin-top:6px; font-size:0.7rem;" onclick="window.cancelOrderGlobal('${order.id}')">إلغاء الطلب</button>
            `;
            container.appendChild(div);
        });
    }

    window.cancelOrderGlobal = async function(orderId) {
        const order = userOrders.find(o => o.id == orderId);
        if(order && order.status !== 'completed' && order.status !== 'cancelled') {
            order.status = 'cancelled';
            await updateOrderStatusInSupabase(orderId, 'cancelled');
            await loadUserOrdersFromSupabase();
            renderOrders();
            alert("تم إلغاء الطلب بنجاح");
        } else alert("لا يمكن إلغاء طلب مكتمل أو ملغي");
    };

    async function createNewOrderLocallyAndSync(service, phone, location, description) {
        if (!currentUser) {
            alert("الرجاء تسجيل الدخول أولاً!");
            showAuthModal();
            return null;
        }
        const tempOrder = {
            service, phone, location: location || 'تم تحديد الموقع', description,
            status: 'pending', timestamp: new Date().toISOString()
        };
        const inserted = await addOrderToSupabase(tempOrder);
        if (inserted) {
            await loadUserOrdersFromSupabase();
        } else {
            // fallback local
            const fakeId = Date.now().toString();
            userOrders.unshift({ id: fakeId, ...tempOrder });
            renderOrders();
        }
        return inserted;
    }

    // Override existing add order from form
    const helpForm = document.getElementById('helpRequestForm');
    if(helpForm) {
        helpForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            if(!currentUser) { alert("يرجى تسجيل الدخول أولاً"); showAuthModal(); return; }
            const serviceType = document.getElementById('serviceType').value;
            const problemDesc = document.getElementById('problemDesc').value;
            const phoneReq = document.getElementById('phoneReq').value;
            let locationLink = document.getElementById('locationLink').value;
            if(!phoneReq) { alert("الرجاء إدخال رقم الهاتف"); return; }
            if(!locationLink) locationLink = "لم يتم تحديد الموقع";
            await createNewOrderLocallyAndSync(serviceType, phoneReq, locationLink, problemDesc);
            helpForm.reset();
            alert("✅ تم إرسال الطلب بنجاح! سيتم توجيه المساعدة قريباً.");
            showPage('myorders');
        });
    }

    const getLoc = document.getElementById('getLocationBtn');
    if(getLoc) {
        getLoc.addEventListener('click', () => {
            if(navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(pos => {
                    const mapsLink = `https://www.google.com/maps?q=${pos.coords.latitude},${pos.coords.longitude}`;
                    document.getElementById('locationLink').value = mapsLink;
                }, () => alert("تعذر تحديد الموقع."));
            }
        });
    }

    // Shake detection
    let lastShake = 0;
    if(window.DeviceMotionEvent) {
        window.addEventListener('devicemotion', (e) => {
            let acc = e.accelerationIncludingGravity;
            if(acc && (Math.abs(acc.x) > 15 || Math.abs(acc.y) > 15 || Math.abs(acc.z) > 15)) {
                const now = Date.now();
                if(now - lastShake > 1500) {
                    lastShake = now;
                    if(currentUser && confirm('🚨 هزاز الهاتف! تريد طلب مساعدة عاجلة؟')) showPage('request');
                    else if(!currentUser) { alert("يرجى تسجيل الدخول أولاً"); showAuthModal(); }
                }
            }
        });
    }

    function showPage(pageId) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active-page'));
        document.getElementById(pageId).classList.add('active-page');
        document.querySelectorAll('.nav-links a').forEach(link => link.classList.remove('active'));
        const activeLink = Array.from(document.querySelectorAll('.nav-links a')).find(a => a.dataset.page === pageId);
        if(activeLink) activeLink.classList.add('active');
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const page = link.dataset.page;
            if(page) showPage(page);
        });
    });
    document.getElementById('quickRequestBtnHome')?.addEventListener('click', () => showPage('request'));
    document.getElementById('refreshOrdersBtn')?.addEventListener('click', async () => { if(currentUser) await loadUserOrdersFromSupabase(); else alert("تسجيل الدخول مطلوب"); });
    logoutNavBtn.addEventListener('click', logoutUser);
    // Auth modal tabs
    loginTab.addEventListener('click', () => { currentMode = 'login'; updateAuthButtonText(); loginTab.classList.add('active'); signupTab.classList.remove('active'); authMessage.innerText = ''; });
    signupTab.addEventListener('click', () => { currentMode = 'signup'; updateAuthButtonText(); signupTab.classList.add('active'); loginTab.classList.remove('active'); authMessage.innerText = ''; });
    authForm.addEventListener('submit', handleAuthSubmit);
    document.getElementById('closeAuthBtn').addEventListener('click', hideAuthModal);
    // Report Issue
    document.getElementById('reportIssue')?.addEventListener('submit', (e) => { e.preventDefault(); alert("شكراً لتبليغك، تم استلامه"); e.target.reset(); });
    generateMovingStars();
    function generateMovingStars() { const starsDiv = document.getElementById('starsContainer'); starsDiv.innerHTML = ''; for(let i=0;i<200;i++) { let star = document.createElement('div'); star.classList.add('star'); star.style.width = (Math.random()*3+1)+'px'; star.style.height = star.style.width; star.style.left = Math.random()*100+'%'; star.style.top = Math.random()*100+'%'; star.style.animation = `floatStar ${8+Math.random()*15}s linear infinite`; starsDiv.appendChild(star); } }
    checkSession();
</script>
</body>
</html>
