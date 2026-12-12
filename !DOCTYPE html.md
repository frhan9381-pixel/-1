<!DOCTYPE html>  
<html lang=**"**ar**"** dir=**"**rtl**"**>  
<head>  
  <meta charset=**"**UTF-8**"**>  
  <meta name=**"**viewport**"** content=**"**width=device-width, initial-scale=1.0**"**>  
  <title>**تحدي** **القدرات** **العامة**</title>  
  <style>  
    **:**root {  
      --bg-primary**:** #0a0f1d;  
      --bg-secondary**:** #0f172a;  
      --card-bg**:** rgba**(**30, 41, 59, 0.8**)**;  
      --text-main**:** #f8fafc;  
      --text-muted**:** #94a3b8;  
      --accent-primary**:** #6366f1;  
      --accent-secondary**:** #06b6d4;  
      --btn-grad-start**:** #4338ca;  
      --btn-grad-end**:** #3b82f6;  
      --btn-alt-grad-start**:** #0e7490;  
      --btn-alt-grad-end**:** #06b6d4;  
      --border-color**:** rgba**(**255, 255, 255, 0.1**)**;  
    }  
  
    body {   
      font-family**:** **'**Segoe UI**'**, Roboto, Helvetica, Arial, sans-serif;   
      text-align**:** center;   
      background**:** linear-gradient**(**135deg, var**(**--bg-primary**)** 0%, var**(**--bg-secondary**)** 100%**)**;  
      color**:** var**(**--text-main**)**;  
      padding**:** 40px 20px;   
      margin**:** 0;  
      min-height**:** 100vh;  
      box-sizing**:** border-box;  
      background-attachment**:** fixed;  
    }  
  
    h1 {   
      font-size**:** 2.75rem;   
      font-weight**:** 700;  
      margin-bottom**:** 12px;   
      background**:** linear-gradient**(**to right, #818cf8, #38bdf8**)**;  
      -webkit-background-clip**:** text;  
      -webkit-text-fill-color**:** transparent;  
    }  
      
    p { color**:** var**(**--text-muted**)**; font-size**:** 1.15rem; margin-top**:** 0; }  
      
    #mode-select, #team-count-select, #team-inputs, #game-board, #stage-summary, #steal-modal { display**:** none; }  
      
    .btn {   
      padding**:** 16px 40px;   
      font-size**:** 18px;   
      font-weight**:** 600;   
      margin**:** 12px;   
      cursor**:** pointer;   
      border**:** none;   
      border-radius**:** 12px;   
      background**:** linear-gradient**(**135deg, var**(**--btn-grad-start**)**, var**(**--btn-grad-end**))**;   
      color**:** white;   
      transition**:** all 0.3s ease;  
      box-shadow**:** 0 4px 15px rgba**(**99, 102, 241, 0.3**)**;  
    }  
    .btn**:**hover**:**not**(:**disabled**)** {   
      transform**:** translateY**(**-2px**)**;   
      box-shadow**:** 0 8px 25px rgba**(**99, 102, 241, 0.5**)**;  
    }  
    .btn**:**disabled {   
      opacity**:** 0.4;   
      cursor**:** not-allowed;   
      background**:** #334155 !important;   
      box-shadow**:** none !important;   
    }  
      
    .btn-alt {   
      background**:** linear-gradient**(**135deg, var**(**--btn-alt-grad-start**)**, var**(**--btn-alt-grad-end**))**;  
      box-shadow**:** 0 4px 15px rgba**(**6, 182, 212, 0.3**)**;  
    }  
    .btn-alt**:**hover**:**not**(:**disabled**)** {  
      box-shadow**:** 0 8px 25px rgba**(**6, 182, 212, 0.5**)**;  
    }  
      
    .question-box {   
      background**:** var**(**--card-bg**)**;   
      backdrop-filter**:** blur**(**16px**)**;   
      padding**:** 40px;   
      border-radius**:** 20px;   
      margin**:** 30px auto;   
      max-width**:** 650px;   
      box-shadow**:** 0 20px 40px -15px rgba**(**0, 0, 0, 0.5**)**;   
      border**:** 1px solid var**(**--border-color**)**;  
    }  
      
    input[type=**"**text**"**] {  
      padding**:** 16px;   
      width**:** 80%;   
      max-width**:** 320px;   
      margin**:** 12px auto;   
      display**:** block;   
      border-radius**:** 12px;   
      border**:** 1px solid var**(**--border-color**)**;  
      background**:** rgba**(**15, 23, 42, 0.8**)**;   
      color**:** white;   
      font-size**:** 16px;   
      text-align**:** center;  
      transition**:** border-color 0.3s;  
    }  
    input[type=**"**text**"**]**:**focus {  
      outline**:** none;  
      border-color**:** var**(**--accent-primary**)**;  
    }  
    input[type=**"**text**"**]**::**placeholder { color**:** #64748b; }  
  
    .options { display**:** flex; flex-direction**:** column; gap**:** 14px; margin-top**:** 30px; }  
      
    .opt-btn {   
      padding**:** 18px;   
      background**:** rgba**(**255, 255, 255, 0.03**)**;   
      border**:** 1px solid var**(**--border-color**)**;   
      border-radius**:** 12px;   
      cursor**:** pointer;   
      font-size**:** 17px;   
      color**:** var**(**--text-main**)**;   
      transition**:** all 0.2s ease;  
      text-align**:** right;  
    }  
    .opt-btn**:**hover**:**not**(:**disabled**)** {   
      background**:** rgba**(**255, 255, 255, 0.08**)**;   
      border-color**:** var**(**--accent-primary**)**;  
      transform**:** translateX**(**-5px**)**;  
    }  
      
    .opt-btn.correct { background**:** #15803d !important; border-color**:** #22c55e; color**:** white; }  
    .opt-btn.wrong { background**:** #b91c1c !important; border-color**:** #ef4444; color**:** white; }  
      
    #scoreboard {  
      display**:** flex; flex-wrap**:** wrap; justify-content**:** center; gap**:** 20px; font-size**:** 1.1rem; font-weight**:** 600; color**:** var**(**--text-main**)**; margin-bottom**:** 25px;  
    }  
    .team-score {   
      background**:** rgba**(**255, 255, 255, 0.05**)**;   
      padding**:** 10px 20px;   
      border-radius**:** 10px;   
      border**:** 1px solid var**(**--border-color**)**;   
    }  
    .team-score.active {   
      border-color**:** var**(**--accent-secondary**)**;   
      color**:** #38bdf8;   
      background**:** rgba**(**6, 182, 212, 0.1**)**;  
    }  
      
    .cards-section {  
      margin-top**:** 35px;   
      background**:** var**(**--card-bg**)**;   
      backdrop-filter**:** blur**(**16px**)**;   
      padding**:** 25px;   
      border-radius**:** 20px;   
      max-width**:** 600px;  
      margin-left**:** auto;   
      margin-right**:** auto;   
      border**:** 1px solid var**(**--border-color**)**;  
    }  
    .cards-grid { display**:** flex; justify-content**:** center; gap**:** 12px; margin-top**:** 20px; flex-wrap**:** wrap; }  
    .cards-grid button {   
      background**:** rgba**(**99, 102, 241, 0.2**)**;   
      border**:** 1px solid rgba**(**99, 102, 241, 0.4**)**;  
      padding**:** 12px 24px;   
      font-size**:** 15px;   
      border-radius**:** 12px;  
      color**:** #e0e7ff;  
      transition**:** all 0.3s;  
    }  
    .cards-grid button**:**hover**:**not**(:**disabled**)** {  
      background**:** rgba**(**99, 102, 241, 0.4**)**;  
    }  
  
    footer {   
      margin-top**:** 60px;   
      padding-top**:** 25px;  
      border-top**:** 1px solid var**(**--border-color**)**;  
      max-width**:** 500px;  
      margin-left**:** auto;  
      margin-right**:** auto;  
    }  
    .footer-title {  
      font-size**:** 0.9rem;  
      letter-spacing**:** 2px;  
      text-transform**:** uppercase;  
      color**:** #64748b;  
      margin-bottom**:** 10px;  
    }  
    .footer-names {  
      display**:** flex;  
      justify-content**:** center;  
      gap**:** 30px;  
      font-size**:** 1.1rem;  
      font-weight**:** 600;  
      color**:** var**(**--text-muted**)**;  
    }  
  </style>  
</head>  
<body>  
  
  <!-- 1. **الشاشة** **الترحيبية** -->  
  <header id=**"**welcome-screen**"**>  
    <h1>**تحدي** **القدرات** **العامة**</h1>  
    <p>**اختبر** **مستواك** **وتنافس** **بذكاء** **في** **بيئة** **تفاعلية**</p>  
    <div style=**"**margin-top**:** 40px;**"**>  
      <button class=**"**btn btn-alt**"** onclick=**"**showModeSelect**()"**>**ابدأ** **اختبار** **مهارتك**</button>  
    </div>  
  </header>  
  
  <!-- 2. **شاشة** **اختيار** **الطريقة** -->  
  <section id=**"**mode-select**"**>  
    <h2>**اختر** **نمط** **اللعب**</h2>  
    <div style=**"**margin-top**:** 30px;**"**>  
      <button class=**"**btn**"** onclick=**"**setMode**('**solo**')"**>**اللاعب** **الفردي**</button>  
      <button class=**"**btn btn-alt**"** onclick=**"**showTeamCountSelect**()"**>**مجموعات** / **فرق**</button>  
    </div>  
  </section>  
  
  <!-- 3. **شاشة** **اختيار** **عدد** **الفرق** -->  
  <section id=**"**team-count-select**"**>  
    <h2>**اختر** **عدد** **الفرق**</h2>  
    <div style=**"**margin-top**:** 30px;**"**>  
      <button class=**"**btn**"** onclick=**"**prepareTeamInputs**(**2**)"**>**فريقين** **(**2**)**</button>  
      <button class=**"**btn btn-alt**"** onclick=**"**prepareTeamInputs**(**3**)"**>3 **فرق**</button>  
      <button class=**"**btn btn-alt**"** onclick=**"**prepareTeamInputs**(**4**)"**>4 **فرق**</button>  
    </div>  
  </section>  
  
  <!-- 4. **شاشة** **إدخال** **أسماء** **الفرق** -->  
  <section id=**"**team-inputs**"**>  
    <h2>**أدخل** **أسماء** **الفرق**</h2>  
    <div id=**"**inputs-container**"** style=**"**display**:** flex; flex-direction**:** column; align-items**:** center;**"**></div>  
    <button class=**"**btn btn-alt**"** onclick=**"**startTeamGame**()"**>**بدء** **التحدي**</button>  
  </section>  
  
  <!-- **نافذة** **اختيار** **الفريق** **السارق** -->  
  <section id=**"**steal-modal**"** class=**"**question-box**"**>  
    <h3>**من** **الفريق** **الذي** **يريد** **سرقة** **السؤال؟**</h3>  
    <div id=**"**steal-teams-list**"** class=**"**options**"**></div>  
  </section>  
  
  <!-- 5. **شاشة** **اللعب** **الرئيسية** -->  
  <main id=**"**game-board**"**>  
    <div id=**"**active-team-banner**"** style=**"**font-size**:** 1.5rem; font-weight**:** 700; margin-bottom**:** 20px; color**:** #38bdf8;**"**></div>  
    <section id=**"**scoreboard**"**></section>  
    <div style=**"**font-size**:** 1rem; color**:** #64748b; margin-bottom**:** 5px;**"** id=**"**timer-display**"**>**الوقت** **المتبقي:** --</div>  
    <div style=**"**font-size**:** 1.1rem; font-weight**:** bold; color**:** var**(**--accent-secondary**)**; margin-bottom**:** 20px;**"** id=**"**stage-display**"**>**المرحلة:** 1</div>  
  
    <div class=**"**question-box**"**>  
      <h2 id=**"**question-text**"** style=**"**text-align**:** right; margin-top**:** 0;**"**>**السؤال** **سيظهر** **هنا**</h2>  
      <div class=**"**options**"** id=**"**options-container**"**></div>  
    </div>  
  
    <div class=**"**cards-section**"**>  
      <h3>**البطاقات** **الاستراتيجية**</h3>  
      <p style=**"**font-size**:** 0.9rem; margin**:** 5px 0;**"**>**(بطاقة** **واحدة** **متاحة** **لكل** **فريق** **في** **المرحلة)**</p>  
      <div class=**"**cards-grid**"** id=**"**cards-container**"**>  
        <button class=**"**btn**"** id=**"**card-steal**"** onclick=**"**attemptSteal**()"**>**سرقة** **السؤال**</button>  
        <button class=**"**btn**"** id=**"**card-double**"** onclick=**"**useCard**('**double**')"**>**مضاعفة** **النقاط**</button>  
        <button class=**"**btn**"** id=**"**card-skip**"** onclick=**"**useCard**('**skip**')"**>**تخطي** **السؤال**</button>  
      </div>  
    </div>  
  </main>  
  
  <!-- 6. **ملخص** **نهاية** **المرحلة** -->  
  <section id=**"**stage-summary**"** class=**"**question-box**"**>  
    <h2 id=**"**summary-title**"**>**انتهت** **المرحلة**</h2>  
    <p id=**"**summary-stats**"** style=**"**margin**:** 20px 0;**"**></p>  
    <div id=**"**summary-buttons**"** style=**"**display**:** flex; flex-direction**:** column; align-items**:** center; gap**:** 10px;**"**>  
    </div>  
  </section>  
  
  <!-- **التوقيع** **المعتمد** **في** **الأسفل** **فقط** -->  
  <footer>  
    <div class=**"**footer-title**"**>**إعداد** **وتطوير**</div>  
    <div class=**"**footer-names**"**>  
      <span>**فرحان** **ناشر** **المطيري**</span>  
      <span>**محمد** **خليف** **المطيري**</span>  
    </div>  
  </footer>  
  
  <script>  
    let currentMode = **''**;  
    let currentPhase = 1;  
    let timer;  
    let timeLeft = 0;  
    let currentQuestion = null;  
    let stageQuestions = [];  
    let stageAnswersCount = 0;  
      
    let teams = [];  
    let currentTeamIndex = 0;  
    let teamsUsedCardInStage = [];  
  
    const questionBank = {  
      1**:** [  
        { q**:** **"قارن** **بين:** 0.9 **و** 0.89**"**, o**:** [**"**0.9 **أكبر"**, **"**0.89 **أكبر"**, **"متساويان"**], a**:** 0 },  
        { q**:** **"إذا** **كان** **س** + 5 = 10**،** **فما** **قيمة** **س؟"**, o**:** [**"**3**"**, **"**4**"**, **"**5**"**], a**:** 2 },  
        { q**:** **"مرادف** **كلمة** **'المهارة'** **هو:"**, o**:** [**"البراعة"**, **"الكسل"**, **"البطء"**], a**:** 0 },  
        { q**:** **"ما** **هو** **ناتج** **ضرب** 12 **في** 8**؟"**, o**:** [**"**86**"**, **"**96**"**, **"**106**"**], a**:** 1 },  
        { q**:** **"أكمل** **النمط:** 5**،** 10**،** 15**،** 20**،** ...**"**, o**:** [**"**22**"**, **"**25**"**, **"**30**"**], a**:** 1 },  
        { q**:** **"كم** **يوماً** **في** **السنة** **العادية؟"**, o**:** [**"**365**"**, **"**366**"**, **"**360**"**], a**:** 0 },  
        { q**:** **"إذا** **كان** **مع** **محمد** 50 **ريالاً** **وصرف** **منها** 20 **ريالاً،** **كم** **تبقى** **معه؟"**, o**:** [**"**30 **ريال"**, **"**20 **ريال"**, **"**40 **ريال"**], a**:** 0 },  
        { q**:** **"ما** **هو** **نصف** **العدد** 100**؟"**, o**:** [**"**40**"**, **"**50**"**, **"**60**"**], a**:** 1 },  
        { q**:** **"مستطيل** **طوله** 5 **وعرضه** 3**،** **ما** **محيطه؟"**, o**:** [**"**15**"**, **"**16**"**, **"**30**"**], a**:** 1 },  
        { q**:** **"عكس** **كلمة** **'شجاع'** **هو:"**, o**:** [**"قوي"**, **"جبان"**, **"ذكي"**], a**:** 1 }  
      ],  
      2**:** [  
        { q**:** **"سار** **شخص** **بسرعة** 100 **كم**/**س** **لمدة** **ساعتين،** **كم** **قطع** **من** **المسافة؟"**, o**:** [**"**150 **كم"**, **"**200 **كم"**, **"**250 **كم"**], a**:** 1 },  
        { q**:** **"أوجد** **الحد** **التالي** **في** **النمط:** 2**،** 4**،** 8**،** 16**،** ...**"**, o**:** [**"**24**"**, **"**32**"**, **"**64**"**], a**:** 1 },  
        { q**:** **"إذا** **كان** **ثمن** 4 **تفاحات** **هو** 8 **ريالات،** **فكم** **ثمن** 10 **تفاحات؟"**, o**:** [**"**16 **ريال"**, **"**18 **ريال"**, **"**20 **ريال"**], a**:** 2 },  
        { q**:** **"النسبة** **المئوية** **لـ** 25 **من** 100 **هي:"**, o**:** [**"**2.5%**"**, **"**25%**"**, **"**250%**"**], a**:** 1 },  
        { q**:** **"مربع** **مساحته** 16**،** **كم** **طول** **ضلعه؟"**, o**:** [**"**2**"**, **"**4**"**, **"**8**"**], a**:** 1 },  
        { q**:** **"إذا** **كانت** **الزاوية** **أ** = 90 **درجة،** **فإنها** **تسمى** **زاوية:"**, o**:** [**"حادة"**, **"قائمة"**, **"منفرجة"**], a**:** 1 },  
        { q**:** **"ما** **ناتج** **قسمة** 144 **على** 12**؟"**, o**:** [**"**10**"**, **"**12**"**, **"**14**"**], a**:** 1 },  
        { q**:** **"مثلث** **أطوال** **أضلاعه** 3**،** 4**،** 5**،** **ما** **نوعه** **بالنسبة** **لأضلاعه؟"**, o**:** [**"متطابق** **الأضلاع"**, **"مختلف** **الأضلاع"**, **"متطابق** **الضلعين"**], a**:** 1 },  
        { q**:** **"إذا** **بدأ** **الحفل** **الساعة** 8**:**30 **واستمر** **ساعتين،** **متى** **ينتهي؟"**, o**:** [**"**9**:**30**"**, **"**10**:**00**"**, **"**10**:**30**"**], a**:** 2 },  
        { q**:** **"كلمة** **'استغفار'** **تبدأ** **بـ:"**, o**:** [**"همزة** **قطع"**, **"همزة** **وصل"**, **"تاء** **مربوطة"**], a**:** 1 }  
      ],  
      3**:** [  
        { q**:** **"إذا** **كان** **سعر** 3 **أقلام** 12 **ريالاً،** **فكم** **سعر** 7 **أقلام؟"**, o**:** [**"**24 **ريال"**, **"**28 **ريال"**, **"**32 **ريال"**], a**:** 1 },  
        { q**:** **"إذا** **كان** **متوسط** 3 **أعداد** **هو** 10**،** **فما** **هو** **مجموعها؟"**, o**:** [**"**20**"**, **"**30**"**, **"**40**"**], a**:** 1 },  
        { q**:** **"ما** **قيمة** **(**3 **س** + 5**)** **إذا** **كانت** **س** = 4**؟"**, o**:** [**"**12**"**, **"**15**"**, **"**17**"**], a**:** 2 },  
        { q**:** **"طائرة** **تطير** **بسرعة** 600 **كم**/**س،** **كم** **تقطع** **في** 15 **دقيقة؟"**, o**:** [**"**100 **كم"**, **"**150 **كم"**, **"**200 **كم"**], a**:** 1 },  
        { q**:** **"إذا** **اشترى** **أحمد** **سلعة** **بتخفيض** 20% **وكان** **سعرها** **الأصلي** 100**،** **فكم** **يدفع؟"**, o**:** [**"**80**"**, **"**90**"**, **"**70**"**], a**:** 0 },  
        { q**:** **"أسطوانة** **نصف** **قطر** **قاعدتها** 2 **وارتفاعها** 5**،** **حجمها** **التقريبي** **يساوي:"**, o**:** [**"**20 **ط"**, **"**10 **ط"**, **"**25 **ط"**], a**:** 0 },  
        { q**:** **"عدد** **إذا** **طرحنا** **من** **ضعفه** 3 **كان** **الناتج** 7**،** **فما** **هو** **العدد؟"**, o**:** [**"**4**"**, **"**5**"**, **"**6**"**], a**:** 1 },  
        { q**:** **"إذا** **كان** **ترتيبك** **في** **السباق** **هو** **الرابع** **من** **البداية** **والرابع** **من** **النهاية،** **كم** **عدد** **المتسابقين؟"**, o**:** [**"**7**"**, **"**8**"**, **"**9**"**], a**:** 0 },  
        { q**:** **"مجموعة** **حل** **المعادلة** **س**^2 - 9 = 0 **في** **ح** **هي:"**, o**:** [**"**{3}**"**, **"**{-3, 3}**"**, **"**{9}**"**], a**:** 1 },  
        { q**:** **"مكعب** **حجمه** 64**،** **كم** **طول** **حرفه؟"**, o**:** [**"**3**"**, **"**4**"**, **"**6**"**], a**:** 1 }  
      ],  
      4**:** [  
        { q**:** **"مستطيل** **طوله** **ضعفا** **عرضه** **ومحيطه** 60**،** **فما** **مساحته؟"**, o**:** [**"**100**"**, **"**200**"**, **"**400**"**], a**:** 1 },  
        { q**:** **"إذا** **كان** 2^**س** = 32**،** **فما** **قيمة** **س؟"**, o**:** [**"**4**"**, **"**5**"**, **"**6**"**], a**:** 1 },  
        { q**:** **"ما** **قيمة** **المقدار:** **(**1/2 + 1/3**)** ÷ 5/6**؟"**, o**:** [**"**1**"**, **"**5/6**"**, **"**6/5**"**], a**:** 0 },  
        { q**:** **"إذا** **كانت** **نسبة** **عمر** **أب** **إلى** **ابنه** 4 **:** 1 **ومجموع** **عمريهما** 50**،** **فكم** **عمر** **الابن؟"**, o**:** [**"**8**"**, **"**10**"**, **"**12**"**], a**:** 1 },  
        { q**:** **"أوجد** **الحد** **المفقود:** 1**،** 1**،** 2**،** 3**،** 5**،** 8**،** ...**"**, o**:** [**"**11**"**, **"**13**"**, **"**14**"**], a**:** 1 },  
        { q**:** **"دائرة** **محيطها** 44 **ط،** **كم** **مساحتها؟"**, o**:** [**"**121 **ط"**, **"**484 **ط"**, **"**22 **ط"**], a**:** 1 },  
        { q**:** **"إذا** **كان** **هناك** 6 **أشخاص** **يتصافحون** **جميعاً،** **كم** **عدد** **المصافحات؟"**, o**:** [**"**12**"**, **"**15**"**, **"**30**"**], a**:** 1 },  
        { q**:** **"قيمة** **المقدار** 3^3 - 2^4 **هي:"**, o**:** [**"**11**"**, **"**9**"**, **"**7**"**], a**:** 0 },  
        { q**:** **"ساعة** **حائط** **تتأخر** 5 **دقائق** **كل** **ساعة،** **كم** **ستتأخر** **في** 12 **ساعة؟"**, o**:** [**"**30 **دقيقة"**, **"**60 **دقيقة"**, **"**90 **دقيقة"**], a**:** 1 },  
        { q**:** **"إذا** **كان** **لوغاريتم** **س** **للأساس** 2 **يساوي** 3**،** **فما** **قيمة** **س؟"**, o**:** [**"**6**"**, **"**8**"**, **"**9**"**], a**:** 1 }  
      ]  
    };  
  
    function showModeSelect**()** {  
      document.getElementById**('**welcome-screen**')**.style.display = **'**none**'**;  
      document.getElementById**('**mode-select**')**.style.display = **'**block**'**;  
    }  
  
    function setMode**(**mode**)** {  
      currentMode = mode;  
      currentPhase = 1;  
      if **(**mode === **'**solo**')** {  
        teams = [{ name**:** **'اللاعب** **الفردي'**, score**:** 0 }];  
        document.getElementById**('**mode-select**')**.style.display = **'**none**'**;  
        startGameLoop**()**;  
      }  
    }  
  
    function showTeamCountSelect**()** {  
      document.getElementById**('**mode-select**')**.style.display = **'**none**'**;  
      document.getElementById**('**team-count-select**')**.style.display = **'**block**'**;  
    }  
  
    function prepareTeamInputs**(**count**)** {  
      document.getElementById**('**team-count-select**')**.style.display = **'**none**'**;  
      const container = document.getElementById**('**inputs-container**')**;  
      container.innerHTML = **''**;  
      for **(**let i = 0; i < count; i++**)** {  
        const input = document.createElement**('**input**')**;  
        input.type = **'**text**'**;  
        input.placeholder = **'اسم** **الفريق** **'** + **(**i + 1**)**;  
        input.className = **'**team-input-field**'**;  
        container.appendChild**(**input**)**;  
      }  
      document.getElementById**('**team-inputs**')**.style.display = **'**block**'**;  
    }  
  
    function startTeamGame**()** {  
      const inputs = document.querySelectorAll**('**.team-input-field**')**;  
      teams = [];  
      inputs.forEach**(**input => {  
        const name = input.value.trim**()** || **'فريق'**;  
        teams.push**(**{ name**:** name, score**:** 0 }**)**;  
      }**)**;  
      currentMode = **'**teams**'**;  
      currentPhase = 1;  
      document.getElementById**('**team-inputs**')**.style.display = **'**none**'**;  
      startGameLoop**()**;  
    }  
  
    function startGameLoop**()** {  
      currentTeamIndex = 0;  
      loadStage**()**;  
    }  
  
    function loadStage**()** {  
      document.getElementById**('**stage-summary**')**.style.display = **'**none**'**;  
      document.getElementById**('**game-board**')**.style.display = **'**block**'**;  
      document.getElementById**('**stage-display**')**.innerText = **'المرحلة:** **'** + currentPhase;  
        
      teamsUsedCardInStage = [];  
        
      const allQuestions = questionBank[currentPhase];  
      stageQuestions = allQuestions.sort**(()** => Math.random**()** - 0.5**)**.slice**(**0, 10**)**;  
      stageAnswersCount = 0;  
  
      if **(**currentPhase === 1**)** timeLeft = 30;  
      if **(**currentPhase === 2**)** timeLeft = 25;  
      if **(**currentPhase === 3**)** timeLeft = 20;  
      if **(**currentPhase === 4**)** timeLeft = 15;  
  
      updateScoreboard**()**;  
      loadNextQuestionForTeam**()**;  
    }  
  
    function loadNextQuestionForTeam**()** {  
      if **(**stageAnswersCount >= stageQuestions.length**)** {  
        endStage**()**;  
        return;  
      }  
  
      currentQuestion = stageQuestions[stageAnswersCount];  
      const activeTeam = teams[currentTeamIndex];  
        
      document.getElementById**('**active-team-banner**')**.innerText = **'الدور:** **'** + activeTeam.name;  
      document.getElementById**('**question-text**')**.innerText = currentQuestion.q;  
        
      const optContainer = document.getElementById**('**options-container**')**;  
      optContainer.innerHTML = **''**;  
  
      currentQuestion.o.forEach**((**opt, index**)** => {  
        const btn = document.createElement**('**button**')**;  
        btn.className = **'**opt-btn**'**;  
        btn.innerText = opt;  
        btn.onclick = **()** => checkAnswer**(**index, btn**)**;  
        optContainer.appendChild**(**btn**)**;  
      }**)**;  
  
      checkCardAvailability**()**;  
      startTimer**()**;  
    }  
  
    function checkCardAvailability**()** {  
      const isCardUsed = teamsUsedCardInStage.includes**(**currentTeamIndex**)**;  
      const cardButtons = document.querySelectorAll**('**.cards-grid button**')**;  
      cardButtons.forEach**(**btn => {  
        btn.disabled = isCardUsed;  
      }**)**;  
    }  
  
    function checkAnswer**(**selectedIndex, btnElement**)** {  
      clearInterval**(**timer**)**;  
      const buttons = document.querySelectorAll**('**.opt-btn**')**;  
      buttons.forEach**(**b => b.disabled = true**)**;  
  
      const isCorrect = **(**selectedIndex === currentQuestion.a**)**;  
      if **(**isCorrect**)** {  
        teams[currentTeamIndex].score += **(**currentPhase * 10**)**;  
        btnElement.classList.add**('**correct**')**;  
      } else {  
        btnElement.classList.add**('**wrong**')**;  
        buttons[currentQuestion.a].classList.add**('**correct**')**;  
      }  
  
      updateScoreboard**()**;  
      stageAnswersCount++;  
  
      setTimeout**(()** => {  
        advanceTurn**()**;  
      }, 1500**)**;  
    }  
  
    function advanceTurn**()** {  
      currentTeamIndex = **(**currentTeamIndex + 1**)** % teams.length;  
      loadNextQuestionForTeam**()**;  
    }  
  
    function updateScoreboard**()** {  
      if **(**currentMode !== **'**teams**')** return;  
      const sb = document.getElementById**('**scoreboard**')**;  
      sb.innerHTML = **''**;  
      teams.forEach**((**team, index**)** => {  
        const div = document.createElement**('**div**')**;  
        div.className = **'**team-score**'** + **(**index === currentTeamIndex ? **'** active**'** **:** **'')**;  
        div.innerText = team.name + **':** **'** + team.score;  
        sb.appendChild**(**div**)**;  
      }**)**;  
    }  
  
    function attemptSteal**()** {  
      if **(**teams.length <= 1**)** return;  
        
      teamsUsedCardInStage.push**(**currentTeamIndex**)**;  
      checkCardAvailability**()**;  
  
      document.getElementById**('**game-board**')**.style.display = **'**none**'**;  
      const modal = document.getElementById**('**steal-modal**')**;  
      modal.style.display = **'**block**'**;  
  
      const list = document.getElementById**('**steal-teams-list**')**;  
      list.innerHTML = **''**;  
  
      teams.forEach**((**t, idx**)** => {  
        if **(**idx !== currentTeamIndex**)** {  
          const btn = document.createElement**('**button**')**;  
          btn.className = **'**btn btn-alt**'**;  
          btn.innerText = t.name;  
          btn.onclick = **()** => confirmSteal**(**idx**)**;  
          list.appendChild**(**btn**)**;  
        }  
      }**)**;  
    }  
  
    function confirmSteal**(**stealingTeamIndex**)** {  
      document.getElementById**('**steal-modal**')**.style.display = **'**none**'**;  
      document.getElementById**('**game-board**')**.style.display = **'**block**'**;  
  
      const stealingTeam = teams[stealingTeamIndex];  
      alert**(**stealingTeam.name + **"** **قام** **بسرقة** **السؤال**!**")**;  
  
      currentTeamIndex = stealingTeamIndex;  
      document.getElementById**('**active-team-banner**')**.innerText = **'الدور** **الآن** **للسرقة:** **'** + stealingTeam.name;  
      checkCardAvailability**()**;  
    }  
  
    function useCard**(**cardType**)** {  
      if **(**teamsUsedCardInStage.includes**(**currentTeamIndex**))** return;  
  
      teamsUsedCardInStage.push**(**currentTeamIndex**)**;  
      checkCardAvailability**()**;  
  
      const activeTeam = teams[currentTeamIndex];  
  
      if **(**cardType === **'**double**')** {  
        activeTeam.score *= 2;  
        alert**("تم** **مضاعفة** **نقاط** **"** + activeTeam.name**)**;  
      } else if **(**cardType === **'**skip**')** {  
        alert**("تم** **تخطي** **السؤال** **لـ** **"** + activeTeam.name**)**;  
        stageAnswersCount++;  
        advanceTurn**()**;  
        return;  
      }  
  
      updateScoreboard**()**;  
    }  
  
    function startTimer**()** {  
      clearInterval**(**timer**)**;  
      document.getElementById**('**timer-display**')**.innerText = **'الوقت** **المتبقي:** **'** + timeLeft;  
      timer = setInterval**(()** => {  
        timeLeft--;  
        document.getElementById**('**timer-display**')**.innerText = **'الوقت** **المتبقي:** **'** + timeLeft;  
        if **(**timeLeft <= 0**)** {  
          clearInterval**(**timer**)**;  
          alert**('انتهى** **الوقت**!**')**;  
          advanceTurn**()**;  
        }  
      }, 1000**)**;  
    }  
  
    function endStage**()** {  
      clearInterval**(**timer**)**;  
      document.getElementById**('**game-board**')**.style.display = **'**none**'**;  
      document.getElementById**('**stage-summary**')**.style.display = **'**block**'**;  
        
      let stats = **'نتائج** **الفرق** **في** **هذه** **المرحلة:**<br>**'**;  
      teams.forEach**(**t => {  
        stats += t.name + **':** **'** + t.score + **'** **نقاط**<br>**'**;  
      }**)**;  
  
      const buttonsContainer = document.getElementById**('**summary-buttons**')**;  
      buttonsContainer.innerHTML = **''**;  
  
      if **(**currentPhase < 4**)** {  
        document.getElementById**('**summary-title**')**.innerText = **'أنهيت** **المرحلة** **'** + currentPhase + **'** **بنجاح**!**'**;  
        document.getElementById**('**summary-stats**')**.innerHTML = stats;  
  
        const nextBtn = document.createElement**('**button**')**;  
        nextBtn.className = **'**btn**'**;  
        nextBtn.innerText = **'الانتقال** **للمرحلة** **التالية'**;  
        nextBtn.onclick = nextStage;  
        buttonsContainer.appendChild**(**nextBtn**)**;  
      } else {  
        document.getElementById**('**summary-title**')**.innerText = **'مبارك** **لك**! **لقد** **أتممت** **جميع** **المراحل** **بنجاح**.**'**;  
        document.getElementById**('**summary-stats**')**.innerHTML = stats +   
          **'**<br><p style=**"**font-size**:** 1.2rem; color**:** #38bdf8; margin-top**:** 20px;**"**>**'** +  
          **'أهلاً** **بك** **يا** **بطل**! **نبارك** **لك** **هذا** **الإنجاز** **الرائع** **وتجاوزك** **لكافة** **اختبارات** **القدرات** **بكل** **جدارة** **واقتدار**.**'** +  
          **'**</p>**'**;  
      }  
  
      const exitBtn = document.createElement**('**button**')**;  
      exitBtn.className = **'**btn btn-alt**'**;  
      exitBtn.style.background = **'**#0e7490**'**;  
      exitBtn.innerText = **'الخروج'**;  
      exitBtn.onclick = goToWelcomeScreen;  
      buttonsContainer.appendChild**(**exitBtn**)**;  
    }  
  
    function nextStage**()** {  
      currentPhase++;  
      loadStage**()**;  
    }  
  
    function goToWelcomeScreen**()** {  
      document.getElementById**('**stage-summary**')**.style.display = **'**none**'**;  
      document.getElementById**('**game-board**')**.style.display = **'**none**'**;  
      document.getElementById**('**welcome-screen**')**.style.display = **'**block**'**;  
    }  
  </script>  
</body>  
</html>  
