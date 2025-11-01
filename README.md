// بيانات الأسئلة (40 سؤال) — النسخة مأخوذة من مدخل المستخدم
const QUESTIONS = [
  { q: "ما هي الآفة الرئيسية التي تتسبب بها الأشعة فوق البنفسجية (UVB) للبشر؟",
    choices:["تحسين كثافة العظام.","التسبب بسرطان الجلد.","المساعدة على إنتاج فيتامين د.","تحسين النظر الليلي."],
    answer:1 },
  { q: "أين تتركز طبقة الأوزون الرئيسية في الغلاف الجوي؟",
    choices:["التروبوسفير.","الميزوسفير.","الثيرموسفير.","الستراتوسفير."],
    answer:3 },
  { q: "ما هي الصيغة الكيميائية الصحيحة لجزيء الأوزون؟",
    choices:["O₂","O₃","O₄","CO₂"],
    answer:1 },
  { q: "ما الوحدة المستخدمة لقياس كمية الأوزون في الغلاف الجوي؟",
    choices:["النيوتن.","دوبسون.","الباسكال.","الجول."],
    answer:1 },
  { q: "ما هي المركبات المسؤولة بشكل رئيسي عن استنزاف طبقة الأوزون؟",
    choices:["ثاني أكسيد الكربون (CO₂).","مركبات الكلوروفلوروكربون (CFCs).","الأكسجين (O₂).","الميثان (CH₄)."],
    answer:1 },
  { q: "ما الدور الرئيسي الذي تلعبه طبقة الأوزون؟",
    choices:["تنظيم درجة حرارة الأرض.","امتصاص الأشعة فوق البنفسجية الضارة.","توفير الأكسجين للتنفس.","تشكيل السحب."],
    answer:1 },
  { q: "ما الهدف الرئيسي من بروتوكول مونتريال؟",
    choices:["مكافحة الفقر.","الحد من انبعاثات ثاني أكسيد الكربون.","حماية طبقة الأوزون من المواد المستنفدة لها.","تنظيم التجارة الدولية."],
    answer:2 },
  { q: "لماذا يكون ثقب الأوزون أكثر وضوحًا فوق القارة القطبية الجنوبية؟",
    choices:["لأنها الأقرب إلى الشمس.","بسبب الظروف الجوية الخاصة التي تساعد على تجمع المركبات المستنفدة للأوزون.","لأنها تنتج كميات كبيرة من مركبات الكلوروفلوروكربون.","بسبب قلة السكان."],
    answer:1 },
  { q: "ما العامل الرئيسي الذي يؤدي إلى تكوين كميات أكبر من الأوزون فوق خط الاستواء؟",
    choices:["انخفاض درجة الحرارة.","قلة التلوث.","شدة وسقوط أشعة الشمس عمودياً طوال العام.","وجود المحيطات."],
    answer:2 },
  { q: "أي من هذه الأجهزة يستخدم لقياس الأوزون من الأقمار الصناعية؟",
    choices:["مقياس الحرارة.","مقياس طيف الأوزون (مثل TOMS).","الميزان.","المسطرة."],
    answer:1 },

  { q: "ما هو التركيز الرئيسي لعلم الكيمياء العضوية؟",
    choices:["دراسة العناصر المعدنية.","دراسة المركبات التي تحتوي على الكربون.","دراسة التفاعلات في الكائنات الحية فقط.","دراسة خواص الماء."],
    answer:1 },
  { q: "أي من العبارات التالية تميز الكتلة عن الوزن؟",
    choices:["الكتلة تتغير بتغير الجاذبية، بينما الوزن ثابت.","الكتلة قوة، بينما الوزن كمية المادة.","الكتلة كمية المادة وثابتة، بينما الوزن قوة ويتغير بالجاذبية.","الكتلة والوزن مترادفان."],
    answer:2 },
  { q: "لماذا يهتم الكيميائي بدراسة المادة على المستوى المجهري؟",
    choices:["لأنه أرخص.","لأن الخصائص المرئية للمادة ناتجة عن سلوكها المجهري.","لأنه لا يمكن رؤية المادة بالعين المجردة.","لأنه أسهل."],
    answer:1 },
  { q: "أي فرع من فروع الكيمياء يهتم بدراسة العمليات الكيميائية داخل جسم الكائن الحي؟",
    choices:["الكيمياء الفيزيائية.","الكيمياء التحليلية.","الكيمياء الحيوية.","الكيمياء غير العضوية."],
    answer:2 },
  { q: "أي من الخيارات التالية يمثل بيانات كمية؟",
    choices:["لون العينة أزرق.","العينة لها رائحة كريهة.","درجة غليان السائل 100 درجة مئوية.","المادة صلبة."],
    answer:2 },

  { q: "ما هو التعريف الأنسب للطريقة العلمية؟",
    choices:["مجموعة من المعتقدات.","عملية منهجية يستخدمها العلماء للتحقق من الظواهر الطبيعية.","طريقة لكتابة التقارير.","نظرية غير قابلة للدحض."],
    answer:1 },
  { q: "ما الفرق الرئيسي بين الفرضية والنظرية؟",
    choices:["الفرضية مثبتة بأدلة كثيرة، بينما النظرية هي مجرد تخمين.","النظرية هي تفسير أولي، بينما الفرضية مثبتة.","الفرضية تفسير قابل للاختبار، بينما النظرية تفسير شامل مدعوم بأدلة.","لا فرق بينهما."],
    answer:2 },
  { q: "في تجربة لاختبار تأثير درجة الحرارة على ذوبان السكر، ما هو المتغير المستقل؟",
    choices:["كمية الماء المستخدمة.","نوع السكر.","درجة حرارة الماء.","الوقت الذي يستغرقه الذوبان."],
    answer:2 },
  { q: "ما هو المتغير التابع في التجربة السابقة؟",
    choices:["كمية الماء المستخدمة.","نوع السكر.","درجة حرارة الماء.","الوقت الذي يستغرقه الذوبان."],
    answer:3 },
  { q: "ما الهدف الأساسي من تحليل نتائج التجربة؟",
    choices:["لإثبات أن الفرضية خاطئة دائمًا.","لتأكيد الفرضية أو نفيها واستخلاص استنتاجات.","لتجاهل البيانات غير المتوقعة.","لإنهاء التقرير بسرعة."],
    answer:1 },

  { q: "أي نوع من البحوث يهدف مباشرة إلى حل مشكلة عملية؟",
    choices:["البحث النظري.","البحث التطبيقي.","البحث التاريخي.","البحث الفلسفي."],
    answer:1 },
  { q: "أي من الخيارات التالية يمثل قانونًا علميًا؟",
    choices:["نظرية التطور.","قانون نيوتن للجاذبية (يصف الجاذبية دون تفسيرها).","فرضية الوجود.","نظرية الانفجار العظيم."],
    answer:1 },
  { q: "ما هو الإجراء الأكثر أهمية للسلامة في المختبر؟",
    choices:["ارتداء المعدات الواقية مثل النظارات والمعطف.","تناول الطعام والشراب.","الجري لإنجاز التجربة بسرعة.","العمل بمفردك دائمًا."],
    answer:0 },
  { q: "أي من هذه الاكتشافات كان غير مقصود (بالصدفة)؟",
    choices:["اكتشاف البنسلين من قبل ألكسندر فلمنج.","وضع جدول دوري من قبل مندليف.","اكتشاف تركيب الحمض النووي من قبل واتسون وكريك.","جميع ما سبق."],
    answer:0 },
  { q: "أي من هذه ليس من فوائد علم الكيمياء؟",
    choices:["تطوير أدوية جديدة.","تلويث البيئة بشكل متعمد.","إنتاج مواد بناء جديدة.","تحسين تقنيات تنقية المياه."],
    answer:1 },

  { q: "عند سكب مادة كيميائية على جلدك، ما أول ما يجب عليك فعله؟",
    choices:["الانتظار لترى ما إذا كان هناك ألم.","غسل المنطقة بماء جاري بكمية كبيرة.","تجفيفها بمنشور.","وضع مرهم دون استشارة."],
    answer:1 },
  { q: "ما هو الغرض من غطاء الدخان (الشفاط) في المختبر؟",
    choices:["لإضاءة منطقة العمل.","لتخزين المواد الكيميائية.","لحماية المستخدم من استنشاق الأبخرة الخطرة.","لتبريد الأدوات الساخنة."],
    answer:2 },
  { q: "أي من هذه المواد الكيميائية يعتبر قابلاً للاشتعال في العادة؟",
    choices:["الماء.","الكحول.","ملح الطعام.","الرمل."],
    answer:1 },
  { q: "اكتشاف مادة السكارين (المحلي الصناعي) هو مثال على:",
    choices:["بحث نظري دقيق.","اكتشاف غير مقصود.","تطبيق للكيمياء الحيوية فقط.","تفاعل مخطّط له بدقة."],
    answer:1 },
  { q: "أي من هذه المجالات لا يعتبر فرعًا رئيسيًا من فروع الكيمياء؟",
    choices:["الكيمياء العضوية.","الكيمياء التحليلية.","كيمياء السحر.","الكيمياء الفيزيائية."],
    answer:2 },

  { q: "أي من هذه العواص تعتبر خاصية كيميائية؟",
    choices:["الكتلة.","اللون.","القابلية للاشتعال.","الكثافة."],
    answer:2 },
  { q: "عندما يتحول الماء من الحالة السائلة إلى الصلبة، يسمى هذا التغير:",
    choices:["تغير كيميائي.","انصهار.","تكثف.","تجمد."],
    answer:3 },
  { q: "المادة النقية التي لا يمكن تحليلها إلى مواد أبسط بالوسائل الكيميائية العادية هي:",
    choices:["المركب.","الخليط.","العنصر.","المحلول."],
    answer:2 },
  { q: "أي من هذه يمثل خليطًا متجانسًا؟",
    choices:["السلطة.","الماء المالح.","الرمل والحصى.","الرغوة."],
    answer:1 },
  { q: "ما الذي تشير إليه \"الكتلة الذرية\" للعنصر؟",
    choices:["عدد الإلكترونات.","عدد البروتونات.","متوسط كتلة ذرات العنصر.","عدد النيوترونات."],
    answer:2 },

  { q: "كم إلكترونًا يوجد في الغلاف الخارجي للعناصر المستقرة (الغازات النبيلة) عادة؟",
    choices:["2 إلكترونات.","8 إلكترونات.","18 إلكترونًا.","الرقم يعتمد على العنصر."],
    answer:1 },
  { q: "ما نوع الرابطة التي تتشارك فيها الذرات بالإلكترونات؟",
    choices:["الرابطة الأيونية.","الرابطة التساهمية.","الرابطة الهيدروجينية.","الرابطة المعدنية."],
    answer:1 },
  { q: "في المعادلة الكيميائية، ماذا يجب أن يكون متساويًا على طرفي السهم؟",
    choices:["عدد الجزيئات فقط.","عدد الذرات لكل عنصر.","حجم المواد المتفاعلة.","كتلة المواد الناتجة فقط."],
    answer:1 },
  { q: "أي من هذه العوامل لا يؤثر عادة في سرعة التفاعل الكيميائي؟",
    choices:["درجة الحرارة.","تركيز المواد المتفاعلة.","وجود عامل حفاز.","لون المواد المتفاعلة."],
    answer:3 },
  { q: "عند إذابة حمض في الماء، يجب دائمًا:",
    choices:["إضافة الماء إلى الحمض.","إضافة الحمض إلى الماء.","خلطهما في نفس الوقت.","تسخين الماء أولاً."],
    answer:1 }
];

// عناصر DOM
const intro = document.getElementById('intro');
const quiz = document.getElementById('quiz');
const results = document.getElementById('results');
const startBtn = document.getElementById('start-btn');
const studentNameInput = document.getElementById('student-name');
const sectionSelect = document.getElementById('section-select');
const chosenSectionEl = document.getElementById('chosen-section');
const sectionInfo = document.getElementById('section-info');

const displayStudent = document.getElementById('display-student');
const displaySection = document.getElementById('display-section');
const qNumberEl = document.getElementById('q-number');
const qTextEl = document.getElementById('q-text');
const optionsEl = document.getElementById('options');
const timerEl = document.getElementById('timer');
const totalQuestionsEl = document.getElementById('total-questions');
const totalTimeEl = document.getElementById('total-time');
const feedbackEl = document.getElementById('feedback');
const scorePercentEl = document.getElementById('score-percent');
const scoreMsgEl = document.getElementById('score-msg');
const reviewListEl = document.getElementById('review-list');
const restartBtn = document.getElementById('restart-btn');

totalQuestionsEl.textContent = QUESTIONS.length;
totalTimeEl.textContent = formatTime(50*60);

// حالة الاختبار
let student = { name:'', section:'' };
let currentIndex = 0;
let answers = []; // {chosen, correctIndex}
let remainingSeconds = 50*60;
let timerInterval = null;
let autoAdvanceTimeout = null;

// أصوات (WebAudio) — نغمتان بسيطة
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
function beep(freq, duration=200, type='sine'){
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type = type;
  o.frequency.value = freq;
  o.connect(g);
  g.connect(audioCtx.destination);
  g.gain.setValueAtTime(0.0001, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.2, audioCtx.currentTime+0.01);
  o.start();
  setTimeout(()=>{ g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime+0.02); o.stop(audioCtx.currentTime+0.03); }, duration);
}

// واجهة
sectionSelect.addEventListener('change', ()=> {
  const v = sectionSelect.value;
  if(v){
    sectionInfo.classList.remove('hidden');
    chosenSectionEl.textContent = v;
    // عند اختيار الشعبة اجعل الخلفية زرقاء
    document.body.style.background = 'linear-gradient(135deg, #4ca3ff, #1e90ff)';
  } else {
    sectionInfo.classList.add('hidden');
    document.body.style.background = 'var(--bg-smooth)';
  }
});

startBtn.addEventListener('click', startQuiz);
restartBtn.addEventListener('click', ()=> location.reload());

function startQuiz(){
  const name = studentNameInput.value.trim();
  const section = sectionSelect.value;
  if(!name || !section){ alert('الرجاء إدخال اسم الطالب واختيار الشعبة'); return; }
  student.name = name;
  student.section = section;

  displayStudent.textContent = student.name;
  displaySection.textContent = student.section;

  intro.classList.add('hidden');
  quiz.classList.remove('hidden');

  // خلفية بنفسجي ناعم أثناء الاختبار (كما طلب) — default purple
  document.body.style.background = 'var(--bg-smooth)';

  currentIndex = 0;
  answers = [];
  remainingSeconds = 50*60;
  renderQuestion();
  startTimer();
}

function renderQuestion(){
  clearTimeout(autoAdvanceTimeout);
  feedbackEl.classList.add('hidden');
  const q = QUESTIONS[currentIndex];
  qNumberEl.textContent = `سؤال ${currentIndex+1}`;
  qTextEl.textContent = q.q;
  optionsEl.innerHTML = '';
  q.choices.forEach((c, idx)=>{
    const d = document.createElement('div');
    d.className = 'option';
    d.textContent = c;
    d.dataset.index = idx;
    d.addEventListener('click', onChoose);
    optionsEl.appendChild(d);
  });
}

function onChoose(e){
  // منع اختيار متعدد
  const clicked = e.currentTarget;
  const idx = Number(clicked.dataset.index);
  const q = QUESTIONS[currentIndex];
  // تسجيل الجواب
  answers[currentIndex] = {chosen: idx, correct: q.answer};
  // تعطيل كل الخيارات مؤقتاً
  Array.from(optionsEl.children).forEach(opt => opt.removeEventListener('click', onChoose));

  const isCorrect = idx === q.answer;
  if(isCorrect){
    // صوت نجاح
    beep(880, 220);
    showFeedback('إجابة صحيحة! يمكنك التقدم.', true);
    // تمييز الخيار الصحيح
    clicked.classList.add('correct');
    // بعد ثانية انتقل
    autoAdvanceTimeout = setTimeout(()=> goNext(), 1000);
  } else {
    // صوت خطأ
    beep(220, 350);
    showFeedback('إجابة خاطئة. حاول مجدداً.', false, q.choices[q.answer]);
    // اظهر الخيار الصحيح مع تمييز
    Array.from(optionsEl.children).forEach(opt=>{
      if(Number(opt.dataset.index) === q.answer) opt.classList.add('correct');
      if(Number(opt.dataset.index) === idx) opt.classList.add('wrong');
    });
    // بعد 2 ثانية انتقل
    autoAdvanceTimeout = setTimeout(()=> goNext(), 2000);
  }
}

function showFeedback(text, ok, correctChoice){
  feedbackEl.classList.remove('hidden');
  feedbackEl.textContent = text + (correctChoice ? ` الإجابة الصحيحة: ${correctChoice}` : '');
  feedbackEl.style.background = ok ? 'rgba(46,204,113,0.12)' : 'rgba(231,76,60,0.12)';
}

function goNext(){
  currentIndex++;
  if(currentIndex >= QUESTIONS.length){
    finishQuiz();
  } else {
    // عند التقدم التلقائي 3 ثواني قبل الانتقال التلقائي بين الأسئلة عند "التنقل التلقائي" العام
    // لكن المستخدم طالب انتقال تلقائي بعد السؤال — هنا الانتقال الفوري لأن زمن التقدم محدد أعلاه.
    renderQuestion();
  }
}

function startTimer(){
  updateTimerDisplay();
  timerInterval = setInterval(()=>{
    remainingSeconds--;
    if(remainingSeconds <= 0){
      clearInterval(timerInterval);
      finishQuiz();
    }
    updateTimerDisplay();
  }, 1000);
}

function updateTimerDisplay(){
  timerEl.textContent = formatTime(remainingSeconds);
}

function finishQuiz(){
  clearInterval(timerInterval);
  clearTimeout(autoAdvanceTimeout);
  quiz.classList.add('hidden');
  results.classList.remove('hidden');

  // احسب النتيجة:
  const correctCount = answers.reduce((s, a, i)=> s + ((a && a.chosen === a.correct) ? 1 : 0), 0);
  const percent = Math.round((correctCount / QUESTIONS.length) * 100);
  scorePercentEl.textContent = `${percent}%`;

  if(percent >= 51) scoreMsgEl.textContent = 'مستواك: ممتاز';
  else scoreMsgEl.textContent = 'مستواك: سيئ';

  // تفاصيل الإجابات: الأسئلة مع الإجابات الصحيحة والإجابة التي اختارها
  reviewListEl.innerHTML = '';
  QUESTIONS.forEach((q, i)=>{
    const item = document.createElement('li');
    const user = answers[i] ? answers[i].chosen : null;
    const userText = (user !== null && user !== undefined) ? q.choices[user] : 'لم يجب';
    const correctText = q.choices[q.answer];
    item.innerHTML = `<strong>س${i+1}:</strong> ${q.q} <br/>
                      إجابتك: ${userText} — الإجابة الصحيحة: ${correctText}`;
    reviewListEl.appendChild(item);
  });
}

// أدوات مساعدة
function formatTime(s){
  const mm = Math.floor(s/60).toString().padStart(2,'0');
  const ss = (s%60).toString().padStart(2,'0');
  return `${mm}:${ss}`;
}

// السماح بتشغيل الصوت بعد تفاعل المستخدم (بعض المتصفحات تحظر WebAudio قبل تفاعل)
document.addEventListener('click', function once(){ audioCtx.resume && audioCtx.resume(); document.removeEventListener('click', once); });
