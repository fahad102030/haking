<!doctype html>
<html lang="ar" dir="rtl" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>دليل الأمن السيبراني للمبتدئين</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&amp;display=swap" rel="stylesheet">
  <style>
        body {
            box-sizing: border-box;
        }
        
        * {
            font-family: 'Tajawal', sans-serif;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #0a0e27 0%, #1a1d3a 50%, #0f1729 100%);
        }
        
        .card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
            cursor: pointer;
        }
        
        .card:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.08);
            border-color: rgba(0, 247, 255, 0.4);
            box-shadow: 0 10px 30px rgba(0, 247, 255, 0.2);
        }
        
        .icon-container {
            background: linear-gradient(135deg, #00f7ff 0%, #0066ff 100%);
            box-shadow: 0 4px 15px rgba(0, 247, 255, 0.3);
        }
        
        .section-title {
            background: linear-gradient(135deg, #00f7ff 0%, #0066ff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #00f7ff 0%, #0066ff 100%);
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 25px rgba(0, 247, 255, 0.4);
        }
        
        .btn-back {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
        }
        
        .btn-back:hover {
            background: rgba(255, 255, 255, 0.15);
            border-color: rgba(0, 247, 255, 0.5);
        }
        
        .code-block {
            background: rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(0, 247, 255, 0.3);
            border-radius: 8px;
            padding: 16px;
            font-family: 'Courier New', monospace;
            direction: ltr;
            text-align: left;
        }
        
        .page-content {
            display: none;
        }
        
        .page-content.active {
            display: block;
        }
        
        .step-number {
            background: linear-gradient(135deg, #00f7ff 0%, #0066ff 100%);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            flex-shrink: 0;
        }
        
        .info-box {
            background: rgba(0, 247, 255, 0.1);
            border-right: 4px solid #00f7ff;
            padding: 16px;
            border-radius: 8px;
            margin: 16px 0;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .animate-fade {
            animation: fadeIn 0.5s ease forwards;
        }
        
        .badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: bold;
            margin: 4px;
        }
        
        .badge-beginner {
            background: rgba(34, 197, 94, 0.2);
            color: #22c55e;
            border: 1px solid #22c55e;
        }
        
        .badge-intermediate {
            background: rgba(251, 191, 36, 0.2);
            color: #fbbf24;
            border: 1px solid #fbbf24;
        }
        
        .badge-advanced {
            background: rgba(239, 68, 68, 0.2);
            color: #ef4444;
            border: 1px solid #ef4444;
        }
    </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full gradient-bg text-white overflow-auto">
  <div class="w-full min-h-full"><!-- Home Page -->
   <div id="home-page" class="page-content active">
    <header class="w-full py-8 px-6">
     <div class="max-w-6xl mx-auto">
      <h1 id="main-title" class="text-5xl font-bold text-center mb-3">دليل الأمن السيبراني للمبتدئين</h1>
      <p id="subtitle" class="text-xl text-center text-gray-300">رحلتك من الصفر إلى الاحتراف في عالم الأمن السيبراني</p>
     </div>
    </header>
    <section class="w-full px-6 py-12">
     <div class="max-w-6xl mx-auto"><!-- Beginner Section -->
      <div class="mb-16">
       <h2 class="section-title text-4xl font-bold mb-8 text-center">🎯 للمبتدئين - ابدأ من هنا</h2>
       <div class="grid md:grid-cols-2 gap-6 mb-8">
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('basics-page')">
         <div class="text-6xl mb-4 text-center">
          📚
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">الأساسيات والمفاهيم</h3><span class="badge badge-beginner">مبتدئ</span>
         <p class="text-gray-300 mb-4 mt-3">افهم المصطلحات والمفاهيم الأساسية</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• ما هو الهاكر؟</li>
          <li>• أنواع الاختراق</li>
          <li>• المصطلحات المهمة</li>
          <li>• الفرق بين الأدوات</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للبدء
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('setup-page')">
         <div class="text-6xl mb-4 text-center">
          ⚙️
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">تجهيز بيئة العمل</h3><span class="badge badge-beginner">مبتدئ</span>
         <p class="text-gray-300 mb-4 mt-3">جهز جهازك وابدأ التدريب</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• تثبيت Kali Linux</li>
          <li>• تثبيت VirtualBox</li>
          <li>• إعداد Termux</li>
          <li>• منصات التدريب المجانية</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للبدء
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('roadmap-page')">
         <div class="text-6xl mb-4 text-center">
          🗺️
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">خارطة طريق التعلم</h3><span class="badge badge-beginner">مبتدئ</span>
         <p class="text-gray-300 mb-4 mt-3">خطة شاملة لتعلم الاختراق الأخلاقي</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• المرحلة الأولى: الأساسيات</li>
          <li>• المرحلة الثانية: الممارسة</li>
          <li>• المرحلة الثالثة: الاحتراف</li>
          <li>• المصادر الموصى بها</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للبدء
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('practice-page')">
         <div class="text-6xl mb-4 text-center">
          💻
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">أول تجربة عملية</h3><span class="badge badge-beginner">مبتدئ</span>
         <p class="text-gray-300 mb-4 mt-3">طبق أول اختراق أخلاقي بخطوات بسيطة</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• فحص شبكتك المنزلية</li>
          <li>• اكتشاف الأجهزة المتصلة</li>
          <li>• فحص منافذ جهازك</li>
          <li>• أمثلة عملية آمنة</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للبدء
         </div>
        </div>
       </div>
      </div><!-- Tools Section -->
      <div class="mb-16">
       <h2 class="section-title text-4xl font-bold mb-8 text-center">🛠️ الأدوات والتقنيات</h2>
       <div class="grid md:grid-cols-2 gap-6">
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('password-page')">
         <div class="text-6xl mb-4 text-center">
          🔐
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">كسر كلمات المرور</h3><span class="badge badge-intermediate">متوسط</span>
         <p class="text-gray-300 mb-4 mt-3">تعلم أدوات اختبار قوة كلمات المرور</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• John the Ripper</li>
          <li>• Hashcat</li>
          <li>• Hydra</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للشرح المفصل
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('network-page')">
         <div class="text-6xl mb-4 text-center">
          🌐
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">فحص الشبكات</h3><span class="badge badge-intermediate">متوسط</span>
         <p class="text-gray-300 mb-4 mt-3">تعلم كيفية فحص وتحليل الشبكات</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• Nmap</li>
          <li>• Wireshark</li>
          <li>• Netdiscover</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للشرح المفصل
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('web-page')">
         <div class="text-6xl mb-4 text-center">
          🌍
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">اختراق المواقع</h3><span class="badge badge-advanced">متقدم</span>
         <p class="text-gray-300 mb-4 mt-3">اختبار أمان تطبيقات الويب</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• Burp Suite</li>
          <li>• SQLmap</li>
          <li>• Nikto &amp; Dirb</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للشرح المفصل
         </div>
        </div>
        <div class="card p-8 rounded-2xl" onclick="navigateToPage('termux-page')">
         <div class="text-6xl mb-4 text-center">
          📱
         </div>
         <h3 class="text-2xl font-bold mb-3 text-center">Termux للجوال</h3><span class="badge badge-beginner">مبتدئ</span>
         <p class="text-gray-300 mb-4 mt-3">استخدام أدوات الاختراق من هاتفك</p>
         <ul class="space-y-2 text-gray-400 text-sm mb-4">
          <li>• تثبيت Termux</li>
          <li>• الأدوات المتاحة</li>
          <li>• أمثلة عملية</li>
         </ul>
         <div class="text-center text-cyan-400 font-bold">
          ← اضغط للشرح المفصل
         </div>
        </div>
       </div>
      </div><!-- Warning -->
      <div class="card p-8 rounded-2xl border-2 border-red-500 border-opacity-50">
       <div class="flex items-start gap-4">
        <div class="text-5xl">
         ⚠️
        </div>
        <div>
         <h3 class="text-2xl font-bold mb-3 text-red-400">تحذير قانوني مهم</h3>
         <p class="text-gray-200 leading-relaxed mb-3">استخدام هذه الأدوات بدون إذن قانوني جريمة. تدرب فقط على:</p>
         <ul class="space-y-2 text-gray-200">
          <li>✓ أجهزتك الشخصية وشبكاتك الخاصة</li>
          <li>✓ منصات التدريب القانونية (TryHackMe، HackTheBox)</li>
          <li>✓ برامج Bug Bounty الرسمية</li>
         </ul>
        </div>
       </div>
      </div>
     </div>
    </section>
   </div><!-- Basics Page -->
   <div id="basics-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">📚 الأساسيات والمفاهيم</h1>
      <p class="text-xl text-gray-300 mb-12">افهم المصطلحات والمفاهيم قبل البدء</p>
      <div class="space-y-8"><!-- What is Hacker -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">🤔 ما هو الهاكر؟</h2>
        <div class="space-y-6">
         <div>
          <h3 class="text-2xl font-bold mb-3 text-green-400">1️⃣ White Hat Hacker (القبعة البيضاء)</h3>
          <p class="text-gray-300 mb-3">الهاكر الأخلاقي - شخص يخترق الأنظمة بإذن قانوني لحمايتها</p>
          <div class="info-box">
           <p class="text-gray-200">✅ <strong>أمثلة:</strong></p>
           <ul class="space-y-1 text-gray-300 mt-2">
            <li>• باحثون في الأمن السيبراني</li>
            <li>• مختبرو الاختراق في الشركات</li>
            <li>• صيادو الثغرات (Bug Bounty Hunters)</li>
           </ul>
          </div>
         </div>
         <div>
          <h3 class="text-2xl font-bold mb-3 text-red-400">2️⃣ Black Hat Hacker (القبعة السوداء)</h3>
          <p class="text-gray-300 mb-3">الهاكر الضار - يخترق الأنظمة بشكل غير قانوني للضرر أو السرقة</p>
          <div class="bg-red-900 bg-opacity-30 border border-red-500 border-opacity-50 rounded-lg p-4">
           <p class="text-red-300">⚠️ <strong>تحذير:</strong> هذا نشاط إجرامي يعاقب عليه القانون!</p>
          </div>
         </div>
         <div>
          <h3 class="text-2xl font-bold mb-3 text-gray-400">3️⃣ Gray Hat Hacker (القبعة الرمادية)</h3>
          <p class="text-gray-300">بين الاثنين - قد يخترق بدون إذن لكن بهدف تنبيه المالكين</p>
         </div>
        </div>
       </div><!-- Important Terms -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">📖 مصطلحات مهمة يجب معرفتها</h2>
        <div class="space-y-4">
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🔍 Reconnaissance (الاستطلاع)</h3>
          <p class="text-gray-300">جمع المعلومات عن الهدف قبل الهجوم</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🎯 Vulnerability (ثغرة أمنية)</h3>
          <p class="text-gray-300">نقطة ضعف في النظام يمكن استغلالها</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">💥 Exploit (استغلال)</h3>
          <p class="text-gray-300">طريقة أو كود يستخدم لاستغلال ثغرة معينة</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🚪 Backdoor (باب خلفي)</h3>
          <p class="text-gray-300">طريقة سرية للدخول إلى النظام بعد اختراقه</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🔐 Hash (هاش)</h3>
          <p class="text-gray-300">تشفير أحادي الاتجاه لكلمات المرور (مثل MD5, SHA256)</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🌐 Port (منفذ)</h3>
          <p class="text-gray-300">بوابة لخدمة معينة (مثل 80 للويب، 22 لـ SSH)</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">💻 Shell (شل)</h3>
          <p class="text-gray-300">واجهة نصية للتحكم في النظام</p>
         </div>
         <div class="border-r-4 border-cyan-400 pr-4">
          <h3 class="text-xl font-bold mb-2 text-cyan-400">🎭 Social Engineering (الهندسة الاجتماعية)</h3>
          <p class="text-gray-300">خداع البشر للحصول على معلومات سرية</p>
         </div>
        </div>
       </div><!-- Attack Types -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">⚔️ أنواع الهجمات الشائعة</h2>
        <div class="grid md:grid-cols-2 gap-6">
         <div class="bg-gradient-to-br from-blue-900 to-transparent p-6 rounded-xl border border-blue-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🎣 Phishing</h3>
          <p class="text-gray-300 text-sm">انتحال صفحات مواقع لسرقة بيانات المستخدمين</p>
         </div>
         <div class="bg-gradient-to-br from-red-900 to-transparent p-6 rounded-xl border border-red-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">💣 DDoS</h3>
          <p class="text-gray-300 text-sm">إغراق الموقع بطلبات كثيرة لإيقافه</p>
         </div>
         <div class="bg-gradient-to-br from-purple-900 to-transparent p-6 rounded-xl border border-purple-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🗄️ SQL Injection</h3>
          <p class="text-gray-300 text-sm">حقن أوامر SQL للوصول إلى قاعدة البيانات</p>
         </div>
         <div class="bg-gradient-to-br from-green-900 to-transparent p-6 rounded-xl border border-green-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🔓 Brute Force</h3>
          <p class="text-gray-300 text-sm">تجربة ملايين كلمات المرور حتى إيجاد الصحيحة</p>
         </div>
         <div class="bg-gradient-to-br from-yellow-900 to-transparent p-6 rounded-xl border border-yellow-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">👤 MITM Attack</h3>
          <p class="text-gray-300 text-sm">التجسس على الاتصال بين طرفين</p>
         </div>
         <div class="bg-gradient-to-br from-pink-900 to-transparent p-6 rounded-xl border border-pink-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🔗 XSS</h3>
          <p class="text-gray-300 text-sm">حقن كود JavaScript ضار في صفحات الويب</p>
         </div>
        </div>
       </div><!-- Ethical Rules -->
       <div class="card p-8 rounded-2xl border-2 border-green-500 border-opacity-50">
        <h2 class="text-3xl font-bold mb-6 text-green-400">✅ قواعد الاختراق الأخلاقي</h2>
        <div class="space-y-4 text-gray-200">
         <div class="flex items-start gap-3"><span class="text-2xl">1️⃣</span>
          <p><strong>احصل على إذن كتابي:</strong> لا تختبر أي نظام بدون موافقة المالك</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">2️⃣</span>
          <p><strong>احترم الخصوصية:</strong> لا تطلع على بيانات المستخدمين الشخصية</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">3️⃣</span>
          <p><strong>أبلغ عن الثغرات:</strong> أخبر المالكين بالمشاكل التي تجدها</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">4️⃣</span>
          <p><strong>لا تسبب أضرار:</strong> لا تحذف بيانات أو توقف خدمات</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">5️⃣</span>
          <p><strong>تعلم باستمرار:</strong> الأمن السيبراني يتطور يومياً</p>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Setup Page -->
   <div id="setup-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">⚙️ تجهيز بيئة العمل</h1>
      <p class="text-xl text-gray-300 mb-12">جهز جهازك خطوة بخطوة للبدء</p>
      <div class="space-y-8"><!-- Kali Linux -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">🐉 تثبيت Kali Linux</h2>
        <p class="text-gray-300 mb-6">نظام التشغيل الأشهر للاختراق الأخلاقي (يحتوي على جميع الأدوات)</p>
        <h3 class="text-2xl font-bold mb-4 text-cyan-400">طريقة 1: VirtualBox (موصى بها للمبتدئين)</h3>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div>
           <h4 class="font-bold mb-2">حمل VirtualBox</h4>
           <p class="text-gray-300 mb-2">اذهب إلى: virtualbox.org</p>
           <p class="text-gray-400 text-sm">حمل النسخة المناسبة لنظامك (Windows/Mac/Linux)</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div>
           <h4 class="font-bold mb-2">حمل Kali Linux</h4>
           <p class="text-gray-300 mb-2">اذهب إلى: kali.org/get-kali</p>
           <p class="text-gray-400 text-sm">اختر: "Virtual Machines" → ثم اختر "VirtualBox"</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div>
           <h4 class="font-bold mb-2">فك ضغط الملف</h4>
           <p class="text-gray-300 mb-2">استخدم 7-Zip أو WinRAR لفك ضغط الملف</p>
           <p class="text-gray-400 text-sm">ستحصل على ملف بامتداد .vbox</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           4
          </div>
          <div>
           <h4 class="font-bold mb-2">استورد في VirtualBox</h4>
           <p class="text-gray-300 mb-2">افتح VirtualBox → File → Import Appliance</p>
           <p class="text-gray-400 text-sm">اختر ملف الـ .vbox واضغط Import</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           5
          </div>
          <div>
           <h4 class="font-bold mb-2">ابدأ النظام</h4>
           <p class="text-gray-300 mb-2">اضغط Start وانتظر التشغيل</p>
           <div class="code-block mt-3"><code class="text-green-400"> اسم المستخدم: kali<br>
              كلمة المرور: kali </code>
           </div>
          </div>
         </div>
        </div>
        <div class="info-box mt-6">
         <p class="font-bold text-cyan-300 mb-2">💡 نصائح مهمة:</p>
         <ul class="space-y-1 text-gray-300">
          <li>• خصص 4GB رام على الأقل للجهاز الوهمي</li>
          <li>• خصص 20GB مساحة تخزين</li>
          <li>• اضبط الشبكة على "Bridged" للفحوصات</li>
         </ul>
        </div>
       </div><!-- Termux Setup -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">📱 إعداد Termux (للجوال)</h2>
        <p class="text-gray-300 mb-6">تطبيق طرفية لينكس على الأندرويد</p>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div>
           <h4 class="font-bold mb-2">التحميل</h4>
           <p class="text-gray-300 mb-2">حمل من F-Droid فقط (ليس Google Play)</p>
           <p class="text-gray-400 text-sm">f-droid.org → ابحث عن Termux</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div>
           <h4 class="font-bold mb-2">الإعداد الأولي</h4>
           <div class="code-block mt-3"><code class="text-green-400"> pkg update &amp;&amp; pkg upgrade -y<br>
              pkg install python git wget nano -y<br>
              termux-setup-storage </code>
           </div>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div>
           <h4 class="font-bold mb-2">تثبيت أدوات أساسية</h4>
           <div class="code-block mt-3"><code class="text-green-400"> pkg install nmap -y<br>
              pkg install hydra -y<br>
              pkg install python -y </code>
           </div>
          </div>
         </div>
        </div>
       </div><!-- Practice Platforms -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">🎮 منصات التدريب المجانية</h2>
        <p class="text-gray-300 mb-6">تدرب بشكل قانوني على أنظمة مخصصة للتعلم</p>
        <div class="grid md:grid-cols-2 gap-6">
         <div class="bg-gradient-to-br from-green-900 to-transparent p-6 rounded-xl border border-green-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🏆 TryHackMe</h3>
          <p class="text-gray-300 text-sm mb-3">الأفضل للمبتدئين - دروس تفاعلية خطوة بخطوة</p>
          <p class="text-cyan-400 text-sm">tryhackme.com</p>
         </div>
         <div class="bg-gradient-to-br from-blue-900 to-transparent p-6 rounded-xl border border-blue-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">📦 HackTheBox</h3>
          <p class="text-gray-300 text-sm mb-3">للمتوسط والمتقدم - تحديات واقعية</p>
          <p class="text-cyan-400 text-sm">hackthebox.com</p>
         </div>
         <div class="bg-gradient-to-br from-purple-900 to-transparent p-6 rounded-xl border border-purple-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🎯 PentesterLab</h3>
          <p class="text-gray-300 text-sm mb-3">تمارين عملية على اختراق الويب</p>
          <p class="text-cyan-400 text-sm">pentesterlab.com</p>
         </div>
         <div class="bg-gradient-to-br from-red-900 to-transparent p-6 rounded-xl border border-red-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🔓 OverTheWire</h3>
          <p class="text-gray-300 text-sm mb-3">ألعاب حرب (wargames) لتعلم الأوامر</p>
          <p class="text-cyan-400 text-sm">overthewire.org</p>
         </div>
         <div class="bg-gradient-to-br from-yellow-900 to-transparent p-6 rounded-xl border border-yellow-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🐝 Bugcrowd University</h3>
          <p class="text-gray-300 text-sm mb-3">دورات مجانية عن Bug Bounty</p>
          <p class="text-cyan-400 text-sm">university.bugcrowd.com</p>
         </div>
         <div class="bg-gradient-to-br from-pink-900 to-transparent p-6 rounded-xl border border-pink-500 border-opacity-30">
          <h3 class="text-xl font-bold mb-3">🎓 Cybrary</h3>
          <p class="text-gray-300 text-sm mb-3">دورات فيديو مجانية في الأمن السيبراني</p>
          <p class="text-cyan-400 text-sm">cybrary.it</p>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Roadmap Page -->
   <div id="roadmap-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">🗺️ خارطة طريق التعلم</h1>
      <p class="text-xl text-gray-300 mb-12">خطة شاملة من الصفر إلى الاحتراف</p>
      <div class="space-y-8"><!-- Phase 1 -->
       <div class="card p-8 rounded-2xl border-2 border-green-500 border-opacity-50">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-6xl">
          1️⃣
         </div>
         <div>
          <h2 class="text-3xl font-bold text-green-400">المرحلة الأولى: الأساسيات</h2>
          <p class="text-gray-300">مدة: شهر واحد</p>
         </div>
        </div>
        <div class="space-y-4">
         <div class="bg-green-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">📚 ماذا تتعلم:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>✓ أساسيات الشبكات (IP, DNS, Ports)</li>
           <li>✓ نظام تشغيل Linux (الأوامر الأساسية)</li>
           <li>✓ كيف يعمل الإنترنت والبروتوكولات</li>
           <li>✓ المصطلحات الأساسية في الأمن السيبراني</li>
          </ul>
         </div>
         <div class="bg-green-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">🎯 الأهداف:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• تثبيت Kali Linux والتعرف عليه</li>
           <li>• إنهاء دورة Linux Fundamentals في TryHackMe</li>
           <li>• فهم كيف تعمل الشبكات المنزلية</li>
          </ul>
         </div>
        </div>
       </div><!-- Phase 2 -->
       <div class="card p-8 rounded-2xl border-2 border-yellow-500 border-opacity-50">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-6xl">
          2️⃣
         </div>
         <div>
          <h2 class="text-3xl font-bold text-yellow-400">المرحلة الثانية: الأدوات والممارسة</h2>
          <p class="text-gray-300">مدة: 2-3 أشهر</p>
         </div>
        </div>
        <div class="space-y-4">
         <div class="bg-yellow-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">🛠️ ماذا تتعلم:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>✓ Nmap لفحص الشبكات</li>
           <li>✓ Burp Suite لاختراق الويب</li>
           <li>✓ Metasploit للاستغلال</li>
           <li>✓ John the Ripper و Hashcat</li>
           <li>✓ أساسيات البرمجة (Python)</li>
          </ul>
         </div>
         <div class="bg-yellow-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">🎯 الأهداف:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• إنهاء 20 غرفة في TryHackMe</li>
           <li>• حل 5 آلات سهلة في HackTheBox</li>
           <li>• كتابة سكريبت Python بسيط</li>
          </ul>
         </div>
        </div>
       </div><!-- Phase 3 -->
       <div class="card p-8 rounded-2xl border-2 border-red-500 border-opacity-50">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-6xl">
          3️⃣
         </div>
         <div>
          <h2 class="text-3xl font-bold text-red-400">المرحلة الثالثة: التخصص والاحتراف</h2>
          <p class="text-gray-300">مدة: 3-6 أشهر</p>
         </div>
        </div>
        <div class="space-y-4">
         <div class="bg-red-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">🎓 اختر تخصص:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>✓ اختراق تطبيقات الويب (Web Pentesting)</li>
           <li>✓ اختراق الشبكات (Network Pentesting)</li>
           <li>✓ اختراق الأجهزة المحمولة (Mobile Pentesting)</li>
           <li>✓ Bug Bounty Hunting</li>
           <li>✓ Reverse Engineering</li>
          </ul>
         </div>
         <div class="bg-red-900 bg-opacity-20 p-4 rounded-lg">
          <h3 class="font-bold mb-2">🎯 الأهداف:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• الحصول على شهادة (CEH أو OSCP)</li>
           <li>• حل 10 آلات متوسطة في HackTheBox</li>
           <li>• المشاركة في برامج Bug Bounty</li>
           <li>• بناء مشاريع خاصة بك</li>
          </ul>
         </div>
        </div>
       </div><!-- Learning Resources -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-6">📚 مصادر تعليمية موصى بها</h2>
        <div class="space-y-6">
         <div>
          <h3 class="text-xl font-bold mb-3 text-cyan-400">🎥 قنوات يوتيوب عربية:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• قناة المبرمج العربي</li>
           <li>• قناة أكاديمية الزيرو</li>
           <li>• قناة نور هوم</li>
          </ul>
         </div>
         <div>
          <h3 class="text-xl font-bold mb-3 text-cyan-400">🎥 قنوات يوتيوب إنجليزية:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• NetworkChuck</li>
           <li>• The Cyber Mentor</li>
           <li>• John Hammond</li>
           <li>• IppSec</li>
          </ul>
         </div>
         <div>
          <h3 class="text-xl font-bold mb-3 text-cyan-400">📖 كتب مهمة:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• The Web Application Hacker's Handbook</li>
           <li>• Penetration Testing by Georgia Weidman</li>
           <li>• Black Hat Python</li>
          </ul>
         </div>
         <div>
          <h3 class="text-xl font-bold mb-3 text-cyan-400">🌐 مواقع مفيدة:</h3>
          <ul class="space-y-2 text-gray-300">
           <li>• HackerOne University</li>
           <li>• PortSwigger Web Security Academy</li>
           <li>• OWASP (أهم مرجع لأمن الويب)</li>
          </ul>
         </div>
        </div>
       </div><!-- Tips -->
       <div class="card p-8 rounded-2xl border-2 border-cyan-500 border-opacity-50">
        <h2 class="text-3xl font-bold mb-6 text-cyan-400">💡 نصائح ذهبية للنجاح</h2>
        <div class="space-y-4 text-gray-200">
         <div class="flex items-start gap-3"><span class="text-2xl">⏰</span>
          <p><strong>التزم بجدول يومي:</strong> ساعة واحدة على الأقل يومياً أفضل من 10 ساعات في يوم واحد</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">✍️</span>
          <p><strong>دون ملاحظاتك:</strong> سجل كل ما تتعلمه في مدونة أو ملف نصي</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">🤝</span>
          <p><strong>انضم لمجتمعات:</strong> Discord servers للهاكرز، مجموعات تيليجرام، Reddit</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">🔁</span>
          <p><strong>مارس باستمرار:</strong> حل تحدي واحد يومياً على الأقل</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">❌</span>
          <p><strong>لا تستسلم:</strong> الجميع يفشل في البداية، الإصرار هو المفتاح</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">🎯</span>
          <p><strong>حدد أهداف واقعية:</strong> تقدم بطيء ثابت أفضل من سرعة بدون اتجاه</p>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Practice Page -->
   <div id="practice-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">💻 أول تجربة عملية</h1>
      <p class="text-xl text-gray-300 mb-12">طبق أول اختراق أخلاقي بخطوات بسيطة</p>
      <div class="space-y-8"><!-- Warning -->
       <div class="card p-6 rounded-2xl border-2 border-yellow-500 border-opacity-50">
        <div class="flex items-center gap-4">
         <div class="text-4xl">
          ⚠️
         </div>
         <div>
          <h3 class="text-xl font-bold text-yellow-400 mb-2">تحذير مهم</h3>
          <p class="text-gray-300">جميع الأوامر التالية آمنة للتطبيق على شبكتك وأجهزتك الشخصية فقط!</p>
         </div>
        </div>
       </div><!-- Exercise 1 -->
       <div class="card p-8 rounded-2xl">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-5xl">
          1️⃣
         </div>
         <h2 class="text-3xl font-bold">اكتشف أجهزة شبكتك</h2>
        </div>
        <p class="text-gray-300 mb-6">تعلم كيف تعرف الأجهزة المتصلة بشبكة Wi-Fi المنزلية</p>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">اعرف عنوان IP الخاص بك</h4>
           <div class="code-block"><code class="text-green-400"> # في لينكس/ماك<br>
              ifconfig<br><br>
              # في ويندوز<br>
              ipconfig </code>
           </div>
           <p class="text-gray-400 text-sm mt-2">ابحث عن رقم مثل: 192.168.1.5</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">افحص الشبكة باستخدام Nmap</h4>
           <div class="code-block"><code class="text-green-400"> # إذا كان IP الخاص بك 192.168.1.5<br>
              nmap -sn 192.168.1.0/24 </code>
           </div>
           <p class="text-gray-400 text-sm mt-2">سيظهر لك جميع الأجهزة المتصلة!</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">افهم النتيجة</h4>
           <div class="info-box">
            <p class="text-gray-200 mb-2">ستشاهد شيء مثل:</p>
            <div class="code-block"><code class="text-green-400"> Nmap scan report for 192.168.1.1<br>
               Host is up (0.0010s latency).<br>
               MAC Address: AA:BB:CC:DD:EE:FF (Router)<br><br>
               Nmap scan report for 192.168.1.10<br>
               Host is up (0.050s latency).<br>
               MAC Address: 11:22:33:44:55:66 (Phone) </code>
            </div>
            <p class="text-gray-300 mt-2">كل جهاز له IP address و MAC address</p>
           </div>
          </div>
         </div>
        </div>
       </div><!-- Exercise 2 -->
       <div class="card p-8 rounded-2xl">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-5xl">
          2️⃣
         </div>
         <h2 class="text-3xl font-bold">افحص منافذ جهازك</h2>
        </div>
        <p class="text-gray-300 mb-6">اعرف الخدمات المفتوحة على جهازك الشخصي</p>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">فحص أساسي للمنافذ</h4>
           <div class="code-block"><code class="text-green-400"> # استبدل YOUR_IP بعنوان IP الخاص بك<br>
              nmap YOUR_IP<br><br>
              # مثال:<br>
              nmap 192.168.1.5 </code>
           </div>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">فحص شامل بمعلومات الخدمات</h4>
           <div class="code-block"><code class="text-green-400"> nmap -sV -A YOUR_IP </code>
           </div>
           <p class="text-gray-400 text-sm mt-2">سيعطيك معلومات تفصيلية عن كل خدمة</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">فهم المنافذ الشائعة</h4>
           <div class="info-box">
            <ul class="space-y-2 text-gray-200">
             <li>• <strong>Port 22:</strong> SSH (اتصال آمن بالسيرفر)</li>
             <li>• <strong>Port 80:</strong> HTTP (مواقع ويب عادية)</li>
             <li>• <strong>Port 443:</strong> HTTPS (مواقع ويب مشفرة)</li>
             <li>• <strong>Port 21:</strong> FTP (نقل الملفات)</li>
             <li>• <strong>Port 3306:</strong> MySQL (قاعدة بيانات)</li>
            </ul>
           </div>
          </div>
         </div>
        </div>
       </div><!-- Exercise 3 -->
       <div class="card p-8 rounded-2xl">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-5xl">
          3️⃣
         </div>
         <h2 class="text-3xl font-bold">اختبر قوة كلمة مرور</h2>
        </div>
        <p class="text-gray-300 mb-6">أنشئ ملف كلمة مرور مشفرة واكسرها</p>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">أنشئ ملف نصي بكلمة مرور</h4>
           <div class="code-block"><code class="text-green-400"> echo "password123" &gt; mypass.txt </code>
           </div>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">شفر كلمة المرور (MD5)</h4>
           <div class="code-block"><code class="text-green-400"> echo -n "password123" | md5sum &gt; hash.txt </code>
           </div>
           <p class="text-gray-400 text-sm mt-2">الآن لديك هاش MD5 لكلمة المرور</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">اكسر الهاش باستخدام John</h4>
           <div class="code-block"><code class="text-green-400"> john --format=raw-md5 hash.txt<br><br>
              # لعرض النتيجة<br>
              john --show hash.txt </code>
           </div>
           <p class="text-gray-400 text-sm mt-2">John سيجد كلمة المرور الأصلية!</p>
          </div>
         </div>
        </div>
        <div class="bg-blue-900 bg-opacity-30 border border-blue-500 border-opacity-50 rounded-lg p-4 mt-6">
         <p class="text-blue-300">💡 <strong>فائدة:</strong> هذا يوضح لماذا يجب استخدام كلمات مرور قوية وطويلة!</p>
        </div>
       </div><!-- Exercise 4 -->
       <div class="card p-8 rounded-2xl">
        <div class="flex items-center gap-4 mb-6">
         <div class="text-5xl">
          4️⃣
         </div>
         <h2 class="text-3xl font-bold">جرب TryHackMe</h2>
        </div>
        <p class="text-gray-300 mb-6">أفضل طريقة للتعلم بشكل آمن وقانوني</p>
        <div class="space-y-4">
         <div class="flex items-start gap-4">
          <div class="step-number">
           1
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">أنشئ حساب مجاني</h4>
           <p class="text-gray-300 mb-2">اذهب إلى: tryhackme.com</p>
           <p class="text-gray-400 text-sm">سجل حساب جديد (مجاني تماماً)</p>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           2
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">ابدأ بمسار المبتدئين</h4>
           <p class="text-gray-300 mb-2">اختر: "Complete Beginner Path"</p>
           <ul class="space-y-1 text-gray-400 text-sm mt-2">
            <li>• Linux Fundamentals</li>
            <li>• Network Fundamentals</li>
            <li>• How The Web Works</li>
           </ul>
          </div>
         </div>
         <div class="flex items-start gap-4">
          <div class="step-number">
           3
          </div>
          <div class="w-full">
           <h4 class="font-bold mb-2">اتصل بالآلات</h4>
           <p class="text-gray-300 mb-2">استخدم OpenVPN أو AttackBox المدمج</p>
           <p class="text-gray-400 text-sm">TryHackMe يعطيك بيئة كاملة للتدريب</p>
          </div>
         </div>
        </div>
        <div class="bg-green-900 bg-opacity-30 border border-green-500 border-opacity-50 rounded-lg p-4 mt-6">
         <p class="text-green-300">🎯 <strong>هدف:</strong> أنهي 5 غرف في TryHackMe خلال أسبوع واحد!</p>
        </div>
       </div><!-- What's Next -->
       <div class="card p-8 rounded-2xl border-2 border-cyan-500 border-opacity-50">
        <h2 class="text-3xl font-bold mb-6 text-cyan-400">🚀 الخطوة التالية</h2>
        <p class="text-gray-200 mb-4 text-lg">بعد إتمام هذه التجارب:</p>
        <div class="space-y-3 text-gray-300">
         <p>1. ارجع إلى قسم "خارطة طريق التعلم" واتبع الخطة</p>
         <p>2. ابدأ بحل تحديات في TryHackMe يومياً</p>
         <p>3. اطلع على أقسام الأدوات الأخرى في هذا الدليل</p>
         <p>4. انضم لمجتمعات الهاكرز على Discord</p>
         <p>5. لا تستسلم - الإصرار هو المفتاح! 💪</p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Password Page (same as before) -->
   <div id="password-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">🔐 أدوات كسر كلمات المرور</h1>
      <p class="text-xl text-gray-300 mb-12">تعلم كيفية اختبار قوة كلمات المرور باستخدام أدوات كالي لينكس</p>
      <div class="space-y-8"><!-- John the Ripper -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">1️⃣ John the Ripper</h2>
        <p class="text-gray-300 mb-6">أداة قوية لكسر كلمات المرور المشفرة والهاش</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت في كالي لينكس:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install john -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # كسر ملف كلمات مرور<br>
           john password.txt<br><br>
           # استخدام قاموس محدد<br>
           john --wordlist=/usr/share/wordlists/rockyou.txt password.txt<br><br>
           # عرض كلمات المرور المكسورة<br>
           john --show password.txt </code>
        </div>
        <div class="bg-yellow-900 bg-opacity-30 border border-yellow-500 border-opacity-50 rounded-lg p-4">
         <p class="text-yellow-300">💡 <strong>نصيحة:</strong> قاموس rockyou.txt يحتوي على ملايين كلمات المرور الشائعة</p>
        </div>
       </div><!-- Hashcat -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">2️⃣ Hashcat</h2>
        <p class="text-gray-300 mb-6">أسرع أداة لكسر الهاش باستخدام معالج الرسومات GPU</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت في كالي لينكس:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install hashcat -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # كسر MD5 hash<br>
           hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt<br><br>
           # كسر SHA256<br>
           hashcat -m 1400 -a 0 hash.txt wordlist.txt<br><br>
           # عرض النتائج<br>
           hashcat -m 0 hash.txt --show </code>
        </div>
        <div class="bg-blue-900 bg-opacity-30 border border-blue-500 border-opacity-50 rounded-lg p-4">
         <p class="text-blue-300">📌 <strong>أنواع الهاش:</strong> -m 0 (MD5), -m 1000 (NTLM), -m 1400 (SHA256)</p>
        </div>
       </div><!-- Hydra -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">3️⃣ Hydra</h2>
        <p class="text-gray-300 mb-6">أداة للهجوم على خدمات تسجيل الدخول (SSH, FTP, HTTP)</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت في كالي لينكس:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install hydra -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # هجوم على SSH<br>
           hydra -l username -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.1<br><br>
           # هجوم على FTP<br>
           hydra -L users.txt -P pass.txt ftp://192.168.1.1<br><br>
           # هجوم على صفحة تسجيل دخول ويب<br>
           hydra -l admin -P passwords.txt 192.168.1.1 http-post-form "/login:user=^USER^&amp;pass=^PASS^:F=incorrect" </code>
        </div>
        <div class="bg-red-900 bg-opacity-30 border border-red-500 border-opacity-50 rounded-lg p-4">
         <p class="text-red-300">⚠️ <strong>تحذير:</strong> استخدام Hydra على أنظمة بدون إذن جريمة قانونية!</p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Network Page (same as before) -->
   <div id="network-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">🌐 أدوات فحص الشبكات</h1>
      <p class="text-xl text-gray-300 mb-12">اكتشف الأجهزة والمنافذ المفتوحة في الشبكة</p>
      <div class="space-y-8"><!-- Nmap -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">1️⃣ Nmap</h2>
        <p class="text-gray-300 mb-6">أقوى أداة لفحص المنافذ والشبكات</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install nmap -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ أوامر أساسية:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # فحص بسيط<br>
           nmap 192.168.1.1<br><br>
           # فحص نطاق IP<br>
           nmap 192.168.1.1-254<br><br>
           # فحص سريع للمنافذ الشائعة<br>
           nmap -F 192.168.1.1<br><br>
           # فحص شامل مع معلومات النظام<br>
           nmap -A 192.168.1.1<br><br>
           # فحص منافذ محددة<br>
           nmap -p 80,443,22 192.168.1.1 </code>
        </div>
        <div class="bg-green-900 bg-opacity-30 border border-green-500 border-opacity-50 rounded-lg p-4">
         <p class="text-green-300">✅ <strong>مثال عملي:</strong> nmap -sV 192.168.1.1 يكشف إصدارات الخدمات</p>
        </div>
       </div><!-- Wireshark -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">2️⃣ Wireshark</h2>
        <p class="text-gray-300 mb-6">تحليل حزم الشبكة بشكل مرئي</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install wireshark -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # تشغيل Wireshark<br>
           sudo wireshark<br><br>
           # استخدام من الطرفية (command line)<br>
           sudo tshark -i eth0<br><br>
           # حفظ الحزم في ملف<br>
           sudo tshark -i eth0 -w capture.pcap </code>
        </div>
        <div class="bg-blue-900 bg-opacity-30 border border-blue-500 border-opacity-50 rounded-lg p-4">
         <p class="text-blue-300">💡 <strong>نصيحة:</strong> استخدم الفلاتر مثل "http" أو "tcp.port==80" لتصفية النتائج</p>
        </div>
       </div><!-- Netdiscover -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">3️⃣ Netdiscover</h2>
        <p class="text-gray-300 mb-6">اكتشاف الأجهزة النشطة في الشبكة</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install netdiscover -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # فحص تلقائي للشبكة<br>
           sudo netdiscover<br><br>
           # فحص نطاق محدد<br>
           sudo netdiscover -r 192.168.1.0/24<br><br>
           # وضع سريع<br>
           sudo netdiscover -r 192.168.1.0/24 -f </code>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Web Page (same as before) -->
   <div id="web-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">🌍 أدوات اختراق المواقع</h1>
      <p class="text-xl text-gray-300 mb-12">اختبار أمان تطبيقات الويب واكتشاف الثغرات</p>
      <div class="space-y-8"><!-- Burp Suite -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">1️⃣ Burp Suite</h2>
        <p class="text-gray-300 mb-6">منصة متكاملة لاختبار أمان تطبيقات الويب</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400"># متوفر افتراضياً في كالي لينكس<br>
          burpsuite</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ طريقة الاستخدام:</h3>
        <div class="space-y-3 text-gray-300">
         <p>1. افتح Burp Suite من القائمة</p>
         <p>2. اذهب إلى Proxy → Options</p>
         <p>3. اضبط المتصفح ليستخدم البروكسي (127.0.0.1:8080)</p>
         <p>4. ابدأ بالتصفح وBurp سيلتقط الطلبات</p>
         <p>5. استخدم Repeater لتعديل الطلبات</p>
         <p>6. استخدم Intruder للهجمات الآلية</p>
        </div>
        <div class="bg-purple-900 bg-opacity-30 border border-purple-500 border-opacity-50 rounded-lg p-4 mt-4">
         <p class="text-purple-300">🎯 <strong>استخدامات:</strong> اختبار SQL Injection, XSS, CSRF, Session Hijacking</p>
        </div>
       </div><!-- SQLmap -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">2️⃣ SQLmap</h2>
        <p class="text-gray-300 mb-6">أداة آلية لاكتشاف واستغلال ثغرات SQL Injection</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt update<br>
          sudo apt install sqlmap -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ أمثلة عملية:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # فحص رابط للثغرات<br>
           sqlmap -u "http://example.com/page.php?id=1"<br><br>
           # استخراج قواعد البيانات<br>
           sqlmap -u "http://example.com/page.php?id=1" --dbs<br><br>
           # استخراج الجداول<br>
           sqlmap -u "http://example.com/page.php?id=1" -D database_name --tables<br><br>
           # استخراج البيانات<br>
           sqlmap -u "http://example.com/page.php?id=1" -D database_name -T users --dump </code>
        </div>
        <div class="bg-red-900 bg-opacity-30 border border-red-500 border-opacity-50 rounded-lg p-4">
         <p class="text-red-300">⚠️ <strong>تحذير:</strong> استخدام SQLmap على مواقع بدون إذن غير قانوني!</p>
        </div>
       </div><!-- Nikto & Dirb -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">3️⃣ Nikto &amp; Dirb</h2>
        <p class="text-gray-300 mb-6">فحص خوادم الويب واكتشاف المجلدات المخفية</p>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التثبيت:</h3>
        <div class="code-block mb-6"><code class="text-green-400">sudo apt install nikto dirb -y</code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ Nikto - فحص الثغرات:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # فحص موقع<br>
           nikto -h http://example.com<br><br>
           # فحص مع منفذ محدد<br>
           nikto -h http://example.com:8080 </code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚡ Dirb - البحث عن مجلدات:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # البحث عن مجلدات مخفية<br>
           dirb http://example.com<br><br>
           # استخدام قاموس مخصص<br>
           dirb http://example.com /usr/share/wordlists/dirb/common.txt </code>
        </div>
        <div class="bg-yellow-900 bg-opacity-30 border border-yellow-500 border-opacity-50 rounded-lg p-4">
         <p class="text-yellow-300">💡 <strong>نصيحة:</strong> Dirb ممتاز لاكتشاف صفحات الإدارة المخفية مثل /admin</p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Termux Page (same as before) -->
   <div id="termux-page" class="page-content">
    <div class="w-full px-6 py-8">
     <div class="max-w-6xl mx-auto"><button onclick="navigateToPage('home-page')" class="btn-back px-6 py-3 rounded-full mb-8 font-bold"> → العودة للرئيسية </button>
      <h1 class="section-title text-5xl font-bold mb-6">📱 استخدام Termux للجوال</h1>
      <p class="text-xl text-gray-300 mb-12">حول هاتفك الأندرويد إلى أداة اختراق محمولة</p>
      <div class="space-y-8"><!-- Installation -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">1️⃣ تثبيت وإعداد Termux</h2>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📥 التحميل:</h3>
        <div class="space-y-3 text-gray-300 mb-6">
         <p>• حمل Termux من F-Droid (ليس من Google Play)</p>
         <p>• الرابط: f-droid.org</p>
         <p>• ابحث عن "Termux" وثبته</p>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">⚙️ الإعداد الأولي:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> # تحديث الحزم<br>
           pkg update &amp;&amp; pkg upgrade -y<br><br>
           # تثبيت الأدوات الأساسية<br>
           pkg install python git wget curl nano -y<br><br>
           # إعطاء صلاحيات التخزين<br>
           termux-setup-storage </code>
        </div>
       </div><!-- Tools -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">2️⃣ تثبيت أدوات الاختراق</h2>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">🔧 Nmap:</h3>
        <div class="code-block mb-6"><code class="text-green-400"> pkg install nmap -y<br>
           nmap 192.168.1.1 </code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">🔧 Metasploit:</h3>
        <div class="code-block mb-6"><code class="text-green-400"> pkg install wget -y<br>
           wget https://raw.githubusercontent.com/gushmazuko/metasploit_in_termux/master/metasploit.sh<br>
           chmod +x metasploit.sh<br>
           ./metasploit.sh </code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">🔧 Hydra:</h3>
        <div class="code-block mb-6"><code class="text-green-400"> pkg install hydra -y<br>
           hydra -l admin -P passwords.txt ssh://192.168.1.1 </code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">🔧 SQLmap:</h3>
        <div class="code-block mb-4"><code class="text-green-400"> git clone https://github.com/sqlmapproject/sqlmap.git<br>
           cd sqlmap<br>
           python sqlmap.py -u "http://example.com/page.php?id=1" </code>
        </div>
       </div><!-- Practical Examples -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">3️⃣ أمثلة عملية</h2>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">📡 فحص شبكة Wi-Fi:</h3>
        <div class="code-block mb-6"><code class="text-green-400"> # معرفة عنوان IP الخاص بك<br>
           ifconfig<br><br>
           # فحص الأجهزة في الشبكة<br>
           nmap -sn 192.168.1.0/24 </code>
        </div>
        <h3 class="text-xl font-bold mb-3 text-cyan-400">🌐 فحص موقع ويب:</h3>
        <div class="code-block mb-6"><code class="text-green-400"> # فحص المنافذ<br>
           nmap -p 80,443,22 example.com<br><br>
           # فحص ثغرات SQL<br>
           cd sqlmap<br>
           python sqlmap.py -u "http://example.com/page.php?id=1" --batch </code>
        </div>
        <div class="bg-green-900 bg-opacity-30 border border-green-500 border-opacity-50 rounded-lg p-4">
         <p class="text-green-300">✅ <strong>ميزة Termux:</strong> يمكنك حمل أدوات الاختراق في جيبك والتدرب في أي مكان!</p>
        </div>
       </div><!-- Tips -->
       <div class="card p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-4">4️⃣ نصائح مهمة</h2>
        <div class="space-y-4 text-gray-300">
         <div class="flex items-start gap-3"><span class="text-2xl">🔋</span>
          <p><strong>البطارية:</strong> أدوات الاختراق تستهلك بطارية كبيرة، استخدم شاحن محمول</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">📶</span>
          <p><strong>الإنترنت:</strong> تحتاج اتصال جيد لتحميل الأدوات والتحديثات</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">⚖️</span>
          <p><strong>القانون:</strong> استخدم الأدوات فقط على شبكاتك وأجهزتك الشخصية</p>
         </div>
         <div class="flex items-start gap-3"><span class="text-2xl">💾</span>
          <p><strong>التخزين:</strong> بعض الأدوات كبيرة (Metasploit ~1GB)، احتفظ بمساحة كافية</p>
         </div>
        </div>
       </div>
       <div class="card p-8 rounded-2xl border-2 border-red-500 border-opacity-50">
        <div class="flex items-start gap-4">
         <div class="text-5xl">
          ⚠️
         </div>
         <div>
          <h3 class="text-2xl font-bold mb-3 text-red-400">تحذير نهائي</h3>
          <p class="text-gray-200 leading-relaxed">استخدام Termux وأدوات الاختراق على شبكات وأنظمة الآخرين بدون إذن جريمة قانونية. استخدمها فقط للتعلم والتدريب على أنظمتك الخاصة أو في منصات قانونية مثل TryHackMe.</p>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Footer -->
   <footer class="w-full px-6 py-8 border-t border-gray-700">
    <div class="max-w-6xl mx-auto text-center text-gray-400">
     <p>تذكر: المعرفة قوة، واستخدامها بمسؤولية واجب 🚀</p>
    </div>
   </footer>
  </div>
  <script>
        const defaultConfig = {
            main_title: "دليل الأمن السيبراني للمبتدئين",
            subtitle: "رحلتك من الصفر إلى الاحتراف في عالم الأمن السيبراني",
            background_color: "#0a0e27",
            accent_color: "#00f7ff",
            text_color: "#ffffff",
            card_color: "#1a1d3a",
            font_family: "Tajawal",
            font_size: 16
        };

        async function onConfigChange(config) {
            const mainTitle = document.getElementById('main-title');
            const subtitle = document.getElementById('subtitle');

            if (mainTitle) mainTitle.textContent = config.main_title || defaultConfig.main_title;
            if (subtitle) subtitle.textContent = config.subtitle || defaultConfig.subtitle;

            const bgColor = config.background_color || defaultConfig.background_color;
            const accentColor = config.accent_color || defaultConfig.accent_color;
            const textColor = config.text_color || defaultConfig.text_color;
            const cardColor = config.card_color || defaultConfig.card_color;

            document.body.style.background = `linear-gradient(135deg, ${bgColor} 0%, ${cardColor} 50%, #0f1729 100%)`;
            document.body.style.color = textColor;

            const iconContainers = document.querySelectorAll('.icon-container');
            iconContainers.forEach(el => {
                el.style.background = `linear-gradient(135deg, ${accentColor} 0%, #0066ff 100%)`;
            });

            const sectionTitles = document.querySelectorAll('.section-title');
            sectionTitles.forEach(el => {
                el.style.background = `linear-gradient(135deg, ${accentColor} 0%, #0066ff 100%)`;
                el.style.webkitBackgroundClip = 'text';
                el.style.webkitTextFillColor = 'transparent';
            });

            const primaryButtons = document.querySelectorAll('.btn-primary');
            primaryButtons.forEach(el => {
                el.style.background = `linear-gradient(135deg, ${accentColor} 0%, #0066ff 100%)`;
            });

            const customFont = config.font_family || defaultConfig.font_family;
            const baseSize = config.font_size || defaultConfig.font_size;
            const baseFontStack = 'sans-serif';

            document.body.style.fontFamily = `${customFont}, ${baseFontStack}`;
            if (mainTitle) mainTitle.style.fontSize = `${baseSize * 3.125}px`;
            if (subtitle) subtitle.style.fontSize = `${baseSize * 1.25}px`;

            const h1Elements = document.querySelectorAll('h1');
            h1Elements.forEach(el => el.style.fontSize = `${baseSize * 3.125}px`);

            const h2Elements = document.querySelectorAll('h2');
            h2Elements.forEach(el => el.style.fontSize = `${baseSize * 1.875}px`);

            const h3Elements = document.querySelectorAll('h3');
            h3Elements.forEach(el => el.style.fontSize = `${baseSize * 1.25}px`);

            const pElements = document.querySelectorAll('p');
            pElements.forEach(el => el.style.fontSize = `${baseSize}px`);
        }

        function mapToCapabilities(config) {
            return {
                recolorables: [
                    {
                        get: () => config.background_color || defaultConfig.background_color,
                        set: (value) => {
                            config.background_color = value;
                            if (window.elementSdk) window.elementSdk.setConfig({ background_color: value });
                        }
                    },
                    {
                        get: () => config.card_color || defaultConfig.card_color,
                        set: (value) => {
                            config.card_color = value;
                            if (window.elementSdk) window.elementSdk.setConfig({ card_color: value });
                        }
                    },
                    {
                        get: () => config.text_color || defaultConfig.text_color,
                        set: (value) => {
                            config.text_color = value;
                            if (window.elementSdk) window.elementSdk.setConfig({ text_color: value });
                        }
                    },
                    {
                        get: () => config.accent_color || defaultConfig.accent_color,
                        set: (value) => {
                            config.accent_color = value;
                            if (window.elementSdk) window.elementSdk.setConfig({ accent_color: value });
                        }
                    }
                ],
                borderables: [],
                fontEditable: {
                    get: () => config.font_family || defaultConfig.font_family,
                    set: (value) => {
                        config.font_family = value;
                        if (window.elementSdk) window.elementSdk.setConfig({ font_family: value });
                    }
                },
                fontSizeable: {
                    get: () => config.font_size || defaultConfig.font_size,
                    set: (value) => {
                        config.font_size = value;
                        if (window.elementSdk) window.elementSdk.setConfig({ font_size: value });
                    }
                }
            };
        }

        function mapToEditPanelValues(config) {
            return new Map([
                ["main_title", config.main_title || defaultConfig.main_title],
                ["subtitle", config.subtitle || defaultConfig.subtitle]
            ]);
        }

        if (window.elementSdk) {
            window.elementSdk.init({
                defaultConfig,
                onConfigChange,
                mapToCapabilities,
                mapToEditPanelValues
            });
        }

        // Navigation system
        function navigateToPage(pageId) {
            document.querySelectorAll('.page-content').forEach(page => {
                page.classList.remove('active');
            });
            
            const targetPage = document.getElementById(pageId);
            if (targetPage) {
                targetPage.classList.add('active');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9b9d890cd35d941b',t:'MTc2NzcyNjgzNS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html> 
