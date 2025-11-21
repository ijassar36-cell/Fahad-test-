<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار الرخصة المهنية للمعلمين</title>
    <style>
        :root {
            --primary-color: #4CAF50;
            --error-color: #f44336;
            --bg-dark: #121212;
            --card-bg: #1e1e1e;
            --text-color: #f5f5f5;
            --border-color: #333;
            --hover-color: #2a2a2a;
        }
        
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--bg-dark);
            color: var(--text-color);
            line-height: 1.6;
            padding: 20px;
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 15px;
            border-bottom: 1px solid var(--border-color);
        }
        
        h1 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }
        
        .question-card {
            background-color: var(--card-bg);
            border-radius: 10px;
            padding: 25px;
            margin-bottom: 25px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }
        
        .question-card:hover {
            transform: translateY(-5px);
        }
        
        .question-text {
            margin-bottom: 20px;
            font-size: 18px;
            line-height: 1.8;
        }
        
        .options-container {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            margin-bottom: 20px;
        }
        
        .option {
            background-color: var(--bg-dark);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
        }
        
        .option:hover {
            background-color: var(--hover-color);
        }
        
        .option-letter {
            display: inline-flex;
            justify-content: center;
            align-items: center;
            width: 30px;
            height: 30px;
            background-color: #333;
            border-radius: 50%;
            margin-left: 10px;
            font-weight: bold;
        }
        
        .correct {
            background-color: rgba(76, 175, 80, 0.2);
            border-color: var(--primary-color);
            color: var(--primary-color);
        }
        
        .incorrect {
            background-color: rgba(244, 67, 54, 0.2);
            border-color: var(--error-color);
            color: var(--error-color);
        }
        
        .result-popup {
            background-color: var(--card-bg);
            border-radius: 8px;
            padding: 15px;
            margin-top: 15px;
            display: none;
            border-left: 4px solid var(--primary-color);
        }
        
        .result-popup.show {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        .result-popup.incorrect {
            border-left-color: var(--error-color);
        }
        
        .explanation {
            margin-top: 10px;
            padding: 10px;
            background-color: rgba(255, 255, 255, 0.05);
            border-radius: 5px;
        }
        
        .correct-answer {
            color: var(--primary-color);
            font-weight: bold;
            margin-top: 10px;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid var(--border-color);
            color: #aaa;
            font-size: 14px;
        }
        
        @media (max-width: 768px) {
            .question-card {
                padding: 15px;
            }
            
            .option {
                padding: 12px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>اختبار الرخصة المهنية للمعلمين</h1>
        </header>
        
        <main id="quiz-container">
            <!-- سيتم إضافة الأسئلة هنا عبر JavaScript -->
        </main>
        
        <footer>
            <p>إعداد المعلم : فهد الخالدي</p>
        </footer>
    </div>

    <script>
        // أسئلة الاختبار
        const questions = [
            {
                question: "أي من النظريات التالية تؤكد على أن التعلم يحدث من خلال التفاعل بين الفرد وبيئته، وأن المعرفة تُبنى بشكل نشط من قبل المتعلم بدلاً من استقبالها بشكل سلبي؟",
                options: [
                    "النظرية السلوكية",
                    "النظرية البنائية",
                    "النظرية الإنسانية",
                    "النظرية المعرفية"
                ],
                correctAnswer: 1, // ب
                explanation: "النظرية البنائية تؤكد على أن المتعلم يبني معرفته بنشاط من خلال التفاعل مع البيئة، وأن المعرفة ليست مجرد استقبال سلبي للمعلومات."
            },
            {
                question: "ما المبدأ الأساسي الذي تقوم عليه نظرية 'الذكاءات المتعددة' التي طرحها هوارد جاردنر، وكيف يمكن للمعلم تطبيقه في الفصل الدراسي؟",
                options: [
                    "جميع الطلاب يمتلكون نفس القدرات العقلية ويجب تعليمهم بنفس الطريقة",
                    "الذكاء هو قدرة واحدة عامة يمكن قياسها باختبارات الذكاء التقليدية",
                    "يوجد أنواع متعددة من الذكاءات، ويجب توفير فرص تعلم تناسب مختلف الذكاءات",
                    "الذكاء اللغوي والمنطقي الرياضي هما الأهم في العملية التعليمية"
                ],
                correctAnswer: 2, // ج
                explanation: "نظرية الذكاءات المتعددة تؤكد على وجود 8 أنواع على الأقل من الذكاءات، ويجب على المعلم تصميم أنشطة تعليمية متنوعة تناسب هذه الذكاءات المختلفة."
            },
            {
                question: "ما الفرق الأساسي بين 'التقويم التكويني' و'التقويم الختامي' من حيث التوقيت والهدف في العملية التعليمية؟",
                options: [
                    "التقويم التكويني يجري في نهاية الدرس، بينما الختامي يجري أثناء الدرس",
                    "التقويم التكويني يهدف إلى تحسين التعلم أثناء حدوثه، بينما الختامي يهدف إلى قياس التعلم النهائي",
                    "التقويم التكويني يعتمد على اختبارات موحدة، بينما الختامي يعتمد على ملاحظات يومية",
                    "لا يوجد فرق جوهري بينهما، ويمكن استخدام المصطلحين بالتبادل"
                ],
                correctAnswer: 1, // ب
                explanation: "التقويم التكويني يجري أثناء عملية التعلم بهدف تحسينها، بينما التقويم الختامي يجري في نهاية العملية لقياس مستوى التحصيل النهائي."
            },
            {
                question: "ما المفهوم الذي يشير إلى قدرة المعلم على فهم واستخدام استراتيجيات تعليمية متنوعة تناسب احتياجات الطلاب المختلفة في الفصل الواحد؟",
                options: [
                    "التعليم المتمايز",
                    "التعليم المبرمج",
                    "التعليم المباشر",
                    "التعليم الإلكتروني"
                ],
                correctAnswer: 0, // أ
                explanation: "التعليم المتمايز هو نهج تعليمي يستجيب لتنوع احتياجات الطلاب في الفصل الواحد من خلال توفير محتوى تعليمي وطرق تدريس متنوعة."
            },
            {
                question: "ما المقصود بـ 'منحنى النسيان' الذي وضعه هيرمان إيبينغهاوس، وكيف يمكن للمعلم الاستفادة منه في تحسين استدعاء المعلومات لدى الطلاب؟",
                options: [
                    "يشير إلى أن المعلومات تُنسى بسرعة بعد تعلمها ثم يتباطأ معدل النسيان تدريجياً",
                    "يشير إلى أن المعلومات تُنسى تدريجياً وبمعدل ثابت بمرور الوقت",
                    "يشير إلى أن المعلومات تُنسى ببطء في البداية ثم يتسارع معدل النسيان",
                    "يشير إلى أن المعلومات تُنسى بشكل عشوائي وغير منتظم"
                ],
                correctAnswer: 0, // أ
                explanation: "منحنى النسيان يوضح أن المعلومات تُنسى بسرعة في الساعات والأيام الأولى بعد التعلم، ثم يتباطأ معدل النسيان، ويمكن للمعلم مواجهة ذلك من خلال المراجعات المنتظمة والمتباعدة."
            },
            {
                question: "ما الدور الأساسي للمعلم في نموذج 'التعلم المقلوب' (Flipped Learning)؟",
                options: [
                    "تقديم المحتوى التعليمي بشكل مباشر في الفصل",
                    "تصميم أنشطة تعاونية وتطبيقية أثناء الحصة الصفية بعد دراسة الطلاب للمحتوى خارج الفصل",
                    "التركيز على التقييمات التقليدية والاختبارات المكتوبة",
                    "تقليل التفاعل مع الطلاب والاعتماد على التعليم الذاتي فقط"
                ],
                correctAnswer: 1, // ب
                explanation: "في التعلم المقلوب، يدرس الطلاب المحتوى النظري خارج الفصل، بينما يركز وقت الحصة على الأنشطة التطبيقية والتعاونية تحت إشراف المعلم."
            },
            {
                question: "ما الفرق الجوهري بين 'التعلم السطحي' و'التعلم العميق' من حيث الاستراتيجيات والنتائج؟",
                options: [
                    "التعلم السطحي يركز على الفهم والتطبيق، بينما العميق يركز على الحفظ والتكرار",
                    "التعلم السطحي يركز على الحفظ دون فهم، بينما العميق يركز على الفهم والربط بالمعلومات السابقة",
                    "التعلم السطحي مناسب للمواد العلمية، بينما العميق مناسب للمواد الأدبية",
                    "لا يوجد فرق حقيقي بينهما، ويعتمد الفرق على قدرات الطالب الفردية"
                ],
                correctAnswer: 1, // ب
                explanation: "التعلم السطحي يعتمد على حفظ المعلومات دون فهم عميق، بينما التعلم العميق يتضمن فهم المعنى والربط بين المفاهيم وتطبيقها في سياقات جديدة."
            },
            {
                question: "ما المبدأ الأساسي الذي تقوم عليه 'نظرية المراحل المعرفية' لبياجيه، وكيف يؤثر على تصميم المناهج التعليمية؟",
                options: [
                    "التطور المعرفي مستمر وبدون مراحل محددة",
                    "التطور المعرفي يحدث من خلال مراحل ثابتة ومتسلسلة مرتبطة بالأعمار",
                    "التطور المعرفي يعتمد فقط على العوامل الوراثية وليس البيئية",
                    "التطور المعرفي يحدث بشكل عشوائي وغير منتظم"
                ],
                correctAnswer: 1, // ب
                explanation: "تقسم نظرية بياجيه التطور المعرفي إلى أربع مراحل ثابتة ومتسلسلة (الحسية الحركية، ما قبل العمليات، العمليات المادية، العمليات المجردة)، ويجب أن تتناسب المناهج مع المرحلة المعرفية للطلاب."
            },
            {
                question: "ما المقصود بـ 'المنطقة التنموية القريبة' في نظرية فيغوتسكي، وكيف يمكن للمعلم الاستفادة منها في التدريس؟",
                options: [
                    "المهام التي يمكن للطالب أداؤها بشكل مستقل تماماً",
                    "المهام التي تتجاوز قدرات الطالب الحالية ولا يمكنه أداؤها حتى بمساعدة",
                    "المهام التي يمكن للطالب أداؤها بمساعدة شخص أكثر كفاءة، ولكن ليس بشكل مستقل",
                    "المهام التي تتطلب مهارات بدنية فقط وليست معرفية"
                ],
                correctAnswer: 2, // ج
                explanation: "المنطقة التنموية القريبة هي الفرق بين ما يمكن للطالب فعله بمفرده وما يمكنه فعله بمساعدة، ويمكن للمعلم الاستفادة منها من خلال تقديم الدعم المناسب لمساعدة الطالب على التقدم."
            },
            {
                question: "ما الدور الأساسي للتقويم الذاتي في عملية التعلم، وكيف يمكن للمعلم تنمية هذه المهارة لدى الطلاب؟",
                options: [
                    "يقلل من دافعية الطلاب للتعلم ويسبب القلق",
                    "يساعد الطلاب على تحمل مسؤولية تعلمهم وتحسين أدائهم",
                    "يُستخدم فقط لتحديد الدرجات النهائية في نهاية الفصل الدراسي",
                    "يعتمد بشكل كامل على تقييم المعلم ولا دور للطالب فيه"
                ],
                correctAnswer: 1, // ب
                explanation: "التقويم الذاتي يساعد الطلاب على تحليل أدائهم وتحديد نقاط القوة والضعف، مما يزيد من استقلاليتهم ومسؤوليتهم تجاه تعلمهم."
            }
        ];

        // الأحرف العربية للخيارات
        const arabicLetters = ['أ', 'ب', 'ج', 'د'];

        // دالة لخلط الخيارات بشكل عشوائي
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // دالة لإنشاء اختبار تفاعلي
        function createQuiz() {
            const quizContainer = document.getElementById('quiz-container');
            
            questions.forEach((q, index) => {
                // خلط الخيارات
                const shuffledOptions = shuffleArray([...q.options]);
                const correctAnswerText = q.options[q.correctAnswer];
                
                // إنشاء بطاقة السؤال
                const questionCard = document.createElement('div');
                questionCard.className = 'question-card';
                questionCard.innerHTML = `
                    <div class="question-text">
                        <h3>السؤال ${index + 1}:</h3>
                        <p>${q.question}</p>
                    </div>
                    <div class="options-container">
                        ${shuffledOptions.map((option, i) => `
                            <div class="option" data-option="${option}">
                                <span class="option-letter">${arabicLetters[i]}</span>
                                ${option}
                            </div>
                        `).join('')}
                    </div>
                    <div class="result-popup" id="result-${index}">
                        <div class="explanation">
                            ${q.explanation}
                        </div>
                    </div>
                `;
                
                quizContainer.appendChild(questionCard);
                
                // إضافة مستمعي الأحداث للخيارات
                const options = questionCard.querySelectorAll('.option');
                options.forEach(option => {
                    option.addEventListener('click', function() {
                        // منع الإجابة المتعددة على نفس السؤال
                        if (this.classList.contains('correct') || this.classList.contains('incorrect')) {
                            return;
                        }
                        
                        const selectedOption = this.getAttribute('data-option');
                        const isCorrect = selectedOption === correctAnswerText;
                        const resultPopup = document.getElementById(`result-${index}`);
                        
                        // تلوين الخيار المختار
                        if (isCorrect) {
                            this.classList.add('correct');
                            this.innerHTML += ' ✅';
                            resultPopup.classList.add('show');
                        } else {
                            this.classList.add('incorrect');
                            this.innerHTML += ' ❌';
                            resultPopup.classList.add('show');
                            resultPopup.classList.add('incorrect');
                            
                            // إظهار الإجابة الصحيحة
                            options.forEach(opt => {
                                if (opt.getAttribute('data-option') === correctAnswerText) {
                                    opt.classList.add('correct');
                                    opt.innerHTML += ' ✅';
                                }
                            });
                        }
                    });
                });
            });
        }

        // تهيئة الاختبار عند تحميل الصفحة
        document.addEventListener('DOMContentLoaded', createQuiz);
    </script>
</body>
</html>
