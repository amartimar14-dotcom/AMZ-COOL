<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agence Amzil - دراسة في روسيا</title>
    <style>
        * { margin:0; padding:0; box-sizing:border-box; font-family:Arial,'Noto Sans Arabic',sans-serif; }
        body { 
            background:linear-gradient(135deg,#D4EDDA 0%,#C8E6C9 50%,#A5D6A7 100%); 
            color:#1B5E20; 
            line-height:1.6; 
        }
        
        /* LOUN GROUNA PURE */
        :root {
            --grouna-pure: #228B22;
            --grouna-dark: #006400;
            --grouna-light: #32CD32;
            --limoni-khfif: #FFFACD;  /* ليموني خفيف */
            --khadra-light: #E8F5E8;
        }
        
        .header { 
            background:linear-gradient(135deg,#006400,#228B22,#32CD32); 
            color:white; 
            text-align:center; 
            padding:30px; 
            box-shadow:0 8px 30px rgba(0,100,0,0.4);
        }
        .header h1 { font-size:2.5em; text-shadow:2px 2px 4px rgba(0,0,0,0.5); }
        
        .hero { 
            background:linear-gradient(rgba(0,100,0,0.85),rgba(34,139,34,0.75)), 
                        url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?w=1400') center/cover; 
            height:450px; 
            display:flex; align-items:center; justify-content:center; text-align:center; color:white; 
        }
        .hero h1 { 
            font-size:3.2em; 
            background:linear-gradient(45deg,#32CD32,#90EE90); 
            -webkit-background-clip:text; 
            -webkit-text-fill-color:transparent; 
            text-shadow:0 0 20px rgba(50,205,50,0.8);
            animation:glow-green 2s ease-in-out infinite alternate;
        }
        @keyframes glow-green { 
            from { filter: drop-shadow(0 0 10px #32CD32); } 
            to { filter: drop-shadow(0 0 25px #32CD32); } 
        }
        
        .container { max-width:1200px; margin:0 auto; padding:25px; }
        
        .services { 
            display:grid; grid-template-columns:repeat(auto-fit,minmax(340px,1fr)); 
            gap:30px; margin:60px 0; 
        }
        .service { 
            background:#F1F8E9; 
            padding:40px; 
            border-radius:25px; 
            box-shadow:0 20px 45px rgba(0,100,0,0.15); 
            text-align:center; 
            border:4px solid #C8E6C9;
            transition:all 0.4s ease;
            position:relative;
        }
        .service:hover { 
            background:#E8F5E8; 
            transform:translateY(-15px) scale(1.02); 
            box-shadow:0 30px 60px rgba(0,100,0,0.25); 
            border-color:#228B22;
        }
        .service h3 { 
            color:#006400; 
            margin-bottom:25px; 
            font-size:1.8em;
            position:relative;
        }
        .service h3::after {
            content:''; position:absolute; bottom:-10px; left:50%; transform:translateX(-50%);
            width:50px; height:4px; background:#228B22; border-radius:2px;
        }
        
        .form-section { 
            background:#E8F5E8; 
            padding:60px; 
            border-radius:35px; 
            box-shadow:0 30px 70px rgba(0,100,0,0.2); 
            margin:60px 0; 
            border:5px solid #228B22;
        }
        .form-section h2 {
            text-align:center; 
            color:#006400; 
            margin-bottom:45px; 
            font-size:2.8em;
        }
        
        .form-group { margin-bottom:30px; }
        label { 
            display:block; margin-bottom:12px; 
            font-weight:bold; color:#006400; 
            font-size:1.2em;
        }
        input, select, textarea { 
            width:100%; padding:20px; 
            border:3px solid #C8E6C9; 
            border-radius:20px; 
            font-size:18px; 
            background:#F1F8E9;
            transition:all 0.3s;
        }
        input:focus, select:focus, textarea:focus { 
            border-color:#228B22; 
            box-shadow:0 0 25px rgba(34,139,34,0.4);
            background:white;
        }
        
        .btn { 
            background:linear-gradient(135deg,#228B22,#32CD32); 
            color:white !important; 
            padding:25px 60px; 
            border:none; 
            border-radius:50px; 
            font-size:22px; 
            font-weight:bold; 
            cursor:pointer; 
            width:100%; 
            text-transform:uppercase;
            box-shadow:0 15px 40px rgba(34,139,34,0.4);
            transition:all 0.3s;
        }
        .btn:hover { 
            background:linear-gradient(135deg,#32CD32,#228B22); 
            transform:scale(1.05) translateY(-5px); 
            box-shadow:0 25px 50px rgba(50,205,50,0.5);
        }
        
        .whatsapp { 
            position:fixed; bottom:30px; right:30px; 
            background:linear-gradient(135deg,#006400,#228B22); 
            color:white; 
            width:80px; height:80px; 
            border-radius:50%; 
            font-size:40px; 
            text-decoration:none; 
            box-shadow:0 20px 45px rgba(0,100,0,0.5); 
            z-index:1000; 
            animation:bounce 2s infinite;
        }
        @keyframes bounce { 
            0%,20%,50%,80%,100%{transform:translateY(0) scale(1);} 
            40%{transform:translateY(-15px) scale(1.1);} 
            60%{transform:translateY(-8px) scale(1.05);} 
        }
        
        .prices { 
            background:#F1F8E9; 
            padding:60px; 
            border-radius:35px; 
            margin:60px 0; 
            border:4px solid #C8E6C9;
            box-shadow:0 25px 60px rgba(0,100,0,0.15);
        }
        .price-card { 
            background:#E8F5E8; 
            padding:45px; 
            border-radius:25px; 
            text-align:center; 
            margin:30px 0; 
            box-shadow:0 25px 50px rgba(0,100,0,0.2); 
            border:3px solid #228B22;
            transition:transform 0.4s;
        }
        .price-card:hover { transform:scale(1.08) translateY(-10px); }
        .price-card h3 { 
            color:#006400; 
            font-size:2.5em; 
            margin-bottom:20px;
            text-shadow:1px 1px 2px rgba(0,0,0,0.1);
        }
        
        footer { 
            background:linear-gradient(135deg,#006400,#228B22); 
            color:white; 
            text-align:center; 
            padding:50px; 
            margin-top:60px;
        }
        
        @media (max-width:768px) { 
            .hero h1 { font-size:2.2em; } 
            .form-section, .prices { padding:40px 25px; margin:40px 15px; }
        }
    </style>
</head>
<body>
    <!-- نفس المحتوى السابق مع لون grouna pure -->
    <header class="header">
        <h1>🟢 وكالة أمزيل - الدراسة في روسيا 🟢</h1>
        <p style="font-size:1.3em;">الدراسة في روسيا بأسعار مغربية • تأشيرة مضمونة 100%</p>
    </header>

    <section class="hero">
        <div>
            <h1>🟢 ابدأ دراستك في روسيا 🟢</h1>
            <p style="font-size:1.4em; font-weight:bold;">4500€/سنة • كل شيء مشمول</p>
        </div>
    </section>

    <div class="container">
        <section class="services">
            <div class="service">
                <h3>🏛️ أفضل الجامعات</h3>
                <p><strong>موسكو • سانت بطرسبرغ • كازان</strong><br>طب • هندسة • إدارة أعمال</p>
            </div>
            <div class="service">
                <h3>✅ تأشيرة مضمونة</h3>
                <p>قبول جامعي + ترجمة + دعم كامل<br><strong>100% نجاح</strong></p>
            </div>
            <div class="service">
                <h3>🏠 سكن فاخر</h3>
                <p>شقق طلابية + كورس روسي مجاني<br><strong>3 أشهر gratis</strong></p>
            </div>
        </section>

        <section class="prices">
            <h2 style="text-align:center; color:#006400; margin-bottom:50px; font-size:3em;">💰 الأسعار</h2>
            <div class="price-card">
                <h3>طب بشري</h3>
                <p style="font-size:1.6em;"><strong>5500€/سنة</strong><br>تأشيرة + سكن + دراسة</p>
            </div>
            <div class="price-card">
                <h3>هندسة</h3>
                <p style="font-size:1.6em;"><strong>4500€/سنة</strong><br>شهادة معترف بها عالمياً</p>
            </div>
        </section>

        <section class="form-section">
            <h2>📝 الحجز المجاني</h2>
            <form id="reservationForm">
                <div class="form-group">
                    <label>الاسم:</label>
                    <input type="text" id="name" placeholder="الاسم الكامل" required>
                </div>
                <div class="form-group">
                    <label>الواتساب:</label>
                    <input type="tel" id="phone" placeholder="+212 6XX XXX XXX" required>
                </div>
                <div class="form-group">
                    <label>الإيميل:</label>
                    <input type="email" id="email" placeholder="example@gmail.com" required>
                </div>
                <div class="form-group">
                    <label>التخصص:</label>
                    <select id="specialty" required>
                        <option value="">---</option>
                        <option>طب بشري</option>
                        <option>هندسة</option>
                        <option>إدارة أعمال</option>
                    </select>
                </div>
                <button type="submit" class="btn">🟢 إرسال الحجز</button>
            </form>
        </section>
    </div>

    <a href="https://wa.me/2126XXXXXXXXX" class="whatsapp" target="_blank">💬</a>

    <script>
        // نفس الـ JS السابق
        document.getElementById('reservationForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const phone = document.getElementById('phone').value;
            window.open(`https://wa.me/2126XXXXXXXXX?text=طلب%20جديد%20من%20${document.getElementById('name').value}`, '_blank');
            alert('✅ تم الإرسال! اتصل بك قريباً');
            this.reset();
        });
    </script>
</body>
</html>
