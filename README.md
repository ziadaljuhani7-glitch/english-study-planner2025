// جاهز للنشر على Vercel أو Netlify
// انسخ المشروع إلى React / Next.js ثم ارفعه مباشرة

export default function EnglishStudyPlanner() {
  const months = [
    {
      title: "الشهر 1-2 | تأسيس قوي",
      goals: [
        "تعلم الأزمنة الأساسية",
        "10 كلمات يوميًا",
        "الاستماع يوميًا بالأكسنت الأمريكي",
        "قراءة قصص بسيطة"
      ],
      resources: {
        grammar: [
          { name: "zAmericanEnglish", url: "https://www.youtube.com/@zAmericanEnglish" },
          { name: "Mostafa Atef", url: "https://www.youtube.com/@MostafaAtefEnglishTrainer" }
        ],
        listening: [
          { name: "Rachel's English", url: "https://www.youtube.com/@rachelsenglish" },
          { name: "ELLLO", url: "https://elllo.org" }
        ],
        vocabulary: [
          { name: "Quizlet", url: "https://quizlet.com" },
          { name: "Vocabulary.com", url: "https://www.vocabulary.com" }
        ]
      }
    },
    {
      title: "الشهر 3-4 | تطوير المستوى",
      goals: [
        "زيادة سرعة الفهم",
        "حل أسئلة ALCPT",
        "تطوير الاستماع",
        "قراءة يومية"
      ],
      resources: {
        grammar: [
          { name: "Perfect English Grammar", url: "https://www.perfect-english-grammar.com" }
        ],
        listening: [
          { name: "English with Lucy", url: "https://www.youtube.com/@EnglishwithLucy" }
        ],
        vocabulary: [
          { name: "Anki", url: "https://apps.ankiweb.net" },
          { name: "Quizlet", url: "https://quizlet.com" }
        ]
      }
    },
    {
      title: "الشهر 5-6 | مرحلة الاختبار",
      goals: [
        "حل نماذج كاملة",
        "زيادة السرعة",
        "مراجعة الأخطاء",
        "Listening مكثف"
      ],
      resources: {
        grammar: [
          { name: "Grammar Review", url: "https://www.perfect-english-grammar.com" }
        ],
        listening: [
          { name: "ALCPT Listening Practice", url: "https://www.youtube.com/results?search_query=ALCPT+listening+practice" }
        ],
        vocabulary: [
          { name: "Daily Vocabulary Review", url: "https://quizlet.com" }
        ]
      }
    }
  ];

  const dailyPlan = [
    { time: "45 دقيقة", task: "Listening بالأكسنت الأمريكي", done: false },
    { time: "45 دقيقة", task: "Grammar", done: false },
    { time: "30 دقيقة", task: "Vocabulary", done: false },
    { time: "30-60 دقيقة", task: "Reading", done: false },
    { time: "30 دقيقة", task: "ALCPT Practice", done: false }
  ];

  const vocabularyWords = [
    "accelerate",
    "glance",
    "insulated",
    "visible",
    "originally",
    "crooked"
  ];

  const weeklyGoals = [
    "إنهاء 5 دروس جرامر",
    "حفظ 70 كلمة",
    "حل نموذج ALCPT",
    "الاستماع لمدة 5 ساعات"
  ];

  const writingTopics = [
    "Describe your daily routine.",
    "Write about your favorite place.",
    "Describe your best friend.",
    "Write about your future goals.",
    "Describe a memorable day in your life."
  ];

  return (
    <div className="min-h-screen bg-gray-100 p-6 text-right">
      <div className="max-w-5xl mx-auto space-y-6">
        <div className="bg-white rounded-3xl shadow-xl p-6">
          <h1 className="text-4xl font-bold mb-4">خطة تعلم الإنجليزية خلال 6 شهور</h1>
          <p className="text-lg text-gray-700">
            خطة مخصصة لتطوير الاستماع، الجرامر، الكلمات، والقراءة استعدادًا لاختبار ALCPT.
          </p>
        </div>

        <div className="grid md:grid-cols-3 gap-6">
          {months.map((month, index) => (
            <div key={index} className="bg-white rounded-3xl shadow-lg p-5">
              <h2 className="text-2xl font-bold mb-4">{month.title}</h2>

              <div className="mb-4">
                <h3 className="font-semibold text-lg mb-2">الأهداف:</h3>
                <ul className="space-y-2 list-disc pr-5">
                  {month.goals.map((goal, i) => (
                    <li key={i}>{goal}</li>
                  ))}
                </ul>
              </div>

              <div className="space-y-4 text-sm text-gray-700">
                <div>
                  <p className="font-bold mb-2">Grammar:</p>
                  <div className="flex flex-wrap gap-2">
                    {month.resources.grammar.map((item, i) => (
                      <a
                        key={i}
                        href={item.url}
                        target="_blank"
                        className="bg-blue-100 text-blue-700 px-3 py-1 rounded-xl"
                      >
                        {item.name}
                      </a>
                    ))}
                  </div>
                </div>

                <div>
                  <p className="font-bold mb-2">Listening:</p>
                  <div className="flex flex-wrap gap-2">
                    {month.resources.listening.map((item, i) => (
                      <a
                        key={i}
                        href={item.url}
                        target="_blank"
                        className="b
