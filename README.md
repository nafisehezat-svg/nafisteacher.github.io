<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نحوه صحیح درس خواندن | ششم ابتدایی</title>
  <style>
    body {
      font-family: "Vazirmatn", Tahoma, sans-serif;
      background: linear-gradient(135deg, #ffecb3, #e1f5fe, #fce4ec);
      margin: 0;
      padding: 0;
      color: #333;
      text-align: right;
    }
    header {
      background: linear-gradient(90deg, #ff9800, #ff5722);
      color: white;
      padding: 25px 15px;
      text-align: center;
      border-bottom-left-radius: 30px;
      border-bottom-right-radius: 30px;
    }
    header h1 {
      margin: 0;
      font-size: 26px;
    }
    header p {
      margin-top: 10px;
      font-size: 16px;
    }
    .container {
      max-width: 900px;
      margin: 20px auto;
      padding: 15px;
    }
    .card {
      background: #ffffff;
      border-radius: 25px;
      padding: 22px;
      margin-bottom: 22px;
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.15);
      border: 3px solid #ffe082;
    }
    .card h2 {
      color: #2e7d32;
      margin-top: 0;
      font-size: 22px;
    }
    .card ul {
      padding-right: 20px;
    }
    .card li {
      margin-bottom: 10px;
      line-height: 1.8;
    }
    .subjects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
    }
    .subject {
      background: linear-gradient(135deg, #b2ebf2, #c8e6c9);
      border-radius: 20px;
      padding: 18px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.3s, background 0.3s;
      border: 2px dashed #4caf50;
    }
    .subject:hover {
      transform: scale(1.05);
      background: #c8e6c9;
    }
    .subject h3 {
      margin: 0;
      color: #1b5e20;
    }
    .tips {
      display: none;
      margin-top: 10px;
      font-size: 14px;
      color: #333;
    }
    .study-plan {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }
    .day {
      flex: 1 1 120px;
      background: #fffde7;
      border: 2px dashed #fbc02d;
      border-radius: 15px;
      padding: 10px;
      text-align: center;
      font-size: 14px;
    }
    .day strong {
      display: block;
      margin-bottom: 5px;
      color: #f57f17;
    }
    button {
      background: #4caf50;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 25px;
      font-size: 15px;
      cursor: pointer;
      margin-top: 10px;
    }
    button:hover {
      background: #388e3c;
    }
    footer {
      text-align: center;
      padding: 20px;
      font-size: 15px;
      color: #444;
      background: #fff3e0;
      border-top-left-radius: 25px;
      border-top-right-radius: 25px;
    }
  </style>
</head>
<body>
  <header>
    <h1>نحوه صحیح درس خواندن</h1>
    <p>ویژه دانش‌آموزان پایه ششم ابتدایی</p>
  </header>

  <div class="container">
    <div class="card">
      <h2>اصول طلایی درس خواندن 📘</h2>
      <ul>
        <li>هر روز در ساعت مشخصی درس بخوان.</li>
        <li>محیط آرام و مرتب برای مطالعه انتخاب کن.</li>
        <li>درس‌ها را به بخش‌های کوچک تقسیم کن.</li>
        <li>بعد از هر ۳۰ تا ۴۰ دقیقه مطالعه، کمی استراحت کن.</li>
        <li>شب‌ها زود بخواب تا مغزت آماده یادگیری باشد.</li>
      </ul>
    </div>

    <div class="card">
      <h2>روش مطالعه درس‌ها ✏️</h2>
      <div class="subjects">
        <div class="subject" onclick="toggleTips('riazi')">
          <h3>ریاضی</h3>
          <div class="tips" id="riazi">تمرین زیاد حل کن، مثال‌ها را مرحله‌به‌مرحله بنویس و اگر اشکال داشتی دوباره تمرین کن.</div>
        </div>
        <div class="subject" onclick="toggleTips('farsi')">
          <h3>فارسی</h3>
          <div class="tips" id="farsi">متن‌ها را با صدای بلند بخوان، معنی لغات را بنویس و املا تمرین کن.</div>
        </div>
        <div class="subject" onclick="toggleTips('oloom')">
          <h3>علوم</h3>
          <div class="tips" id="oloom">شکل‌ها را خوب ببین، خلاصه‌نویسی کن و مطالب را به زبان خودت توضیح بده.</div>
        </div>
        <div class="subject" onclick="toggleTips('motaleat')">
          <h3>مطالعات اجتماعی</h3>
          <div class="tips" id="motaleat">درس‌ها را داستان‌وار بخوان و از نقشه و جدول استفاده کن.</div>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>نمونه برنامه هفتگی 📅</h2>
      <div class="study-plan">
        <div class="day"><strong>شنبه</strong>ریاضی + فارسی</div>
        <div class="day"><strong>یکشنبه</strong>علوم + املا</div>
        <div class="day"><strong>دوشنبه</strong>ریاضی + مطالعات</div>
        <div class="day"><strong>سه‌شنبه</strong>علوم + فارسی</div>
        <div class="day"><strong>چهارشنبه</strong>مرور همه درس‌ها</div>
      </div>
      <button onclick="showMessage()">یادآوری مهم</button>
        </div>

    <div class="card">
      <h2>نکات روانشناسی برای یادگیری بهتر 🧠🌈</h2>
      <ul>
        <li><strong>با حال خوب درس بخوان:</strong> وقتی شاد و آرام هستی، مغزت خیلی بهتر یاد می‌گیرد. قبل از درس خواندن نفس عمیق بکش و لبخند بزن 😊</li>
        <li><strong>اعتماد به نفس داشته باش:</strong> به خودت بگو «من می‌تونم یاد بگیرم». این جمله ساده، مغزت را قوی‌تر می‌کند.</li>
        <li><strong>اشتباه کردن طبیعی است:</strong> اگر سوالی را غلط حل کردی ناراحت نشو. اشتباه‌ها به ما کمک می‌کنند بهتر یاد بگیریم.</li>
        <li><strong>تشویق خیلی مهم است:</strong> بعد از انجام تکالیف یا خوب درس خواندن، به خودت یک جایزه کوچک بده 🍎⭐</li>
        <li><strong>مقایسه نکن:</strong> خودت را با دوستانت مقایسه نکن. هر کسی سرعت یادگیری خودش را دارد.</li>
        <li><strong>هدف کوچک تعیین کن:</strong> مثلاً بگو «امروز فقط ۵ سوال ریاضی حل می‌کنم». رسیدن به هدف‌های کوچک، حس خوبی می‌دهد.</li>
        <li><strong>بدن سالم = ذهن قوی:</strong> خواب کافی، غذای سالم و کمی بازی و تحرک، یادگیری را آسان‌تر می‌کند ⚽🥗</li>
        <li><strong>درس را توضیح بده:</strong> اگر بتوانی درس را برای پدر، مادر یا دوستت توضیح بدهی یعنی خیلی خوب یاد گرفتی.</li>
      </ul>
    </div>
  </div>
  <footer>
    موفق باشی 🌟 با برنامه‌ریزی و تمرین، یادگیری خیلی شیرین می‌شود.
  </footer>

  <script>
    function toggleTips(id) {
      const el = document.getElementById(id);
      el.style.display = el.style.display === 'block' ? 'none' : 'block';
    }

    function showMessage() {
      alert('یادت باشد: هر روز کمی درس خواندن خیلی بهتر از شب امتحان است! 😊');
    }
  </script>
</body>
</html>
