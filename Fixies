<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>The Fixies Grammar Book | 13 Chapters - 13 Different Exercise Types</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Poppins', 'Georgia', 'Times New Roman', serif;
            background: #d9c8a9;
            background-image: radial-gradient(circle at 25% 40%, rgba(245, 222, 179, 0.6) 2%, transparent 2.5%),
                              radial-gradient(circle at 70% 85%, rgba(200, 160, 100, 0.4) 1.5%, transparent 2%);
            background-size: 40px 40px, 35px 35px;
            margin: 0;
            padding: 30px 20px;
            color: #2c2418;
        }

        .book-wrapper {
            max-width: 1400px;
            margin: 0 auto;
            background: #fff6e8;
            border-radius: 32px;
            box-shadow: 0 30px 45px rgba(0, 0, 0, 0.3), inset 0 1px 4px rgba(255, 255, 200, 0.8);
            overflow: hidden;
            border: 1px solid #e7cba5;
        }

        .book-header {
            background: linear-gradient(135deg, #f5bc70, #e09d3e);
            padding: 25px 30px;
            text-align: center;
            border-bottom: 8px solid #b4621a;
        }

        .book-header h1 {
            font-size: 3rem;
            margin: 0;
            font-family: 'Georgia', serif;
            color: #2d2b1f;
            text-shadow: 3px 3px 0 #ffdd99;
        }

        .book-header p {
            font-size: 1.2rem;
            font-style: italic;
            color: #2c2b1a;
            background: #fff0cf;
            display: inline-block;
            padding: 6px 24px;
            border-radius: 40px;
            margin-top: 12px;
        }

        .story-intro {
            background: #fef1df;
            margin: 20px 30px 0 30px;
            padding: 18px 25px;
            border-radius: 48px;
            font-size: 1.05rem;
            border-left: 12px solid #f3a638;
        }

        .chapter-nav {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
            padding: 20px 20px 0 20px;
            background: #f7e9d5;
            border-bottom: 2px solid #ebd5b0;
        }

        .chapter-btn {
            background: #e7cfaa;
            border: none;
            padding: 8px 18px;
            font-weight: bold;
            font-family: monospace;
            border-radius: 40px;
            cursor: pointer;
            transition: 0.1s;
            font-size: 0.9rem;
            color: #4a341a;
        }

        .chapter-btn.active {
            background: #f5b642;
            color: #2b2b0c;
            box-shadow: 0 2px 6px rgba(0,0,0,0.2);
        }

        .chapter-btn:hover {
            background: #f0c674;
            transform: translateY(-2px);
        }

        .story-pages {
            background: #fffbf0;
            padding: 30px 30px 40px;
            min-height: 600px;
        }

        .chapter-content {
            display: none;
            animation: fadeIn 0.3s ease;
        }

        .chapter-content.active-chapter {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px);}
            to { opacity: 1; transform: translateY(0);}
        }

        .story-text {
            background: #fff2e2;
            padding: 20px 25px;
            border-radius: 60px;
            margin-bottom: 28px;
            font-size: 1.05rem;
            line-height: 1.45;
            border: 1px solid #f3dbb5;
            box-shadow: inset 0 1px 4px #fff8e7, 0 6px 12px rgba(0,0,0,0.05);
        }

        .exercise-section {
            background: #ffffffdb;
            border-radius: 48px;
            padding: 15px 20px;
            border: 2px solid #fbda9b;
        }

        .exercise-title {
            font-size: 1.5rem;
            font-weight: bold;
            background: #fddc9c;
            display: inline-block;
            padding: 6px 28px;
            border-radius: 60px;
            margin-bottom: 18px;
            color: #4f3518;
        }

        .task-type-badge {
            display: inline-block;
            background: #ffd966;
            font-size: 0.8rem;
            padding: 4px 16px;
            border-radius: 30px;
            margin-left: 15px;
            vertical-align: middle;
            font-weight: bold;
        }

        .tasks-container {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .task-item {
            background: #fef7e8;
            padding: 18px 20px;
            border-radius: 40px;
            border-left: 8px solid #ffb347;
        }

        .task-question {
            font-size: 1rem;
            font-weight: 500;
            margin-bottom: 12px;
            line-height: 1.4;
        }

        .answer-area {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 12px;
            margin-top: 10px;
        }

        .answer-input {
            flex: 2;
            min-width: 200px;
            padding: 10px 16px;
            border-radius: 40px;
            border: 2px solid #cfb584;
            font-family: monospace;
            font-size: 0.95rem;
            background: white;
        }

        .check-btn-single {
            background: #ffaa44;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .feedback-icon {
            font-size: 1.6rem;
            min-width: 50px;
            text-align: center;
        }

        .exercise-footer {
            margin-top: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .exercise-progress {
            background: #ecd9b4;
            padding: 6px 20px;
            border-radius: 50px;
            font-weight: bold;
        }

        .check-all-ex {
            background: #598b4b;
            color: white;
            border: none;
            padding: 8px 24px;
            border-radius: 40px;
            cursor: pointer;
            font-weight: bold;
        }

        .global-score-area {
            background: #e2cfaa;
            margin: 15px 30px 20px;
            padding: 12px 20px;
            border-radius: 60px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            font-weight: bold;
        }

        .reset-global {
            background: #b4621a;
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            cursor: pointer;
        }

        .correct-feedback { color: #2a7a2a; }
        .wrong-feedback { color: #c0392b; }
        .hint-text { font-size: 0.8rem; color: #b97f2e; margin-top: 8px; }

        @media (max-width: 750px) {
            .answer-area { flex-direction: column; align-items: stretch; }
            .story-pages { padding: 20px; }
        }
    </style>
</head>
<body>
<div class="book-wrapper">
    <div class="book-header">
        <h1>📖 THE FIXIES GRAMMAR BOOK 📖</h1>
        <p>⚙️ 13 Chapters — 13 Different Types of Exercises! ⚙️</p>
    </div>
    <div class="story-intro">
        🌟 <strong>Welcome, young Fixie helper!</strong> Each chapter tells a new story about Simka, Nolik, Papus and the Fixies.<br>
        🔥 <strong>Every chapter has a UNIQUE exercise type</strong>: fill in blanks, error correction, word order, multiple choice, tense choice, question formation, negation, rewriting, matching, translation, listening simulation, creative writing, and final review!<br>
        📚 Click on any chapter button below and practice Present Simple, Present Continuous & Ordinal Numerals!
    </div>

    <div class="chapter-nav" id="chapterNav"></div>
    <div class="story-pages" id="storyPages"></div>

    <div class="global-score-area">
        <span>🏆 TOTAL FIXIE SCORE: </span>
        <span id="globalScoreSpan">0 / 130 correct</span>
        <button class="reset-global" id="globalResetBtn">⟳ Reset Entire Book</button>
    </div>
</div>

<script>
    // ============================================================
    // 13 CHAPTERS - EACH WITH A DIFFERENT EXERCISE TYPE
    // Each chapter has 10 tasks, but all tasks in a chapter are the SAME TYPE
    // Types: 1=Fill blanks, 2=Error correction, 3=Word order, 4=Multiple choice, 
    // 5=Choose tense, 6=Question formation, 7=Make negative, 8=Rewrite with ordinal,
    // 9=Matching (verb pairs), 10=Translation (Russian to English), 11=Listening/reading simulation,
    // 12=Creative sentence building, 13=Final mixed review
    // ============================================================
    
    const ordinalNames = {
        1:"First",2:"Second",3:"Third",4:"Fourth",5:"Fifth",6:"Sixth",7:"Seventh",
        8:"Eighth",9:"Ninth",10:"Tenth",11:"Eleventh",12:"Twelfth",13:"Thirteenth"
    };
    
    const storyThemes = [
        "The Fixies live inside your home! One night, Simka discovers a broken phone charger. She calls Nolik to help. They must use the first rule of fixing: always check the cord.",
        "Papus teaches the young Fixies about the second secret of electricity. 'Never touch a wire with wet hands!' Right now, he is showing them a special tool.",
        "Masya is preparing a surprise repair party. She invites all Fixies. Meanwhile, Digit is learning the third rule: 'Listen to the device.'",
        "Grandpa tells the legend of the golden screw. The fourth legend says that every tool has a soul. The Fixies are listening carefully.",
        "Fire is racing against time. He has to fix a tablet before humans wake up. The fifth attempt is always the most important!",
        "Verta organizes a training session. The sixth exercise is about measuring voltage. Everyone is practicing right now.",
        "Nolik accidentally breaks a remote control. Simka helps him with the seventh step: 'Stay calm and find the diagram.'",
        "Toola invents a new gadget. The eighth invention makes repairs three times faster. The Fixies are testing it now.",
        "Igrek explores a mysterious laptop. The ninth discovery is a hidden compartment. He is calling for backup.",
        "The whole team works together to fix a washing machine. The tenth mission becomes a great success. They are celebrating!",
        "The eleventh challenge: a smart fridge stops working. Simka and Nolik are analyzing the motherboard while Grandpa explains the rules.",
        "The twelfth night, Papus shares the secret of patience. 'Every repair teaches you something new.' The Fixies are writing down his words.",
        "The final chapter! The thirteenth rule: always help secretly and with joy. The Fixies are preparing a big surprise for the whole house."
    ];
    
    // Generate 10 tasks for a given chapter based on its type
    function generateTasksForChapter(chapterNum) {
        const ch = chapterNum;
        const ordinal = ordinalNames[ch].toLowerCase();
        const tasks = [];
        
        // TYPE 1: Fill in the blanks (Present Simple vs Continuous + ordinal)
        if (ch === 1) {
            for (let i = 1; i <= 10; i++) {
                tasks.push({
                    text: `${i}. The ${ordinal} rule: Every Fixie always _____ (to help) secretly. Right now, Simka _____ (to fix) the ${i === 1 ? 'first' : i === 2 ? 'second' : i === 3 ? 'third' : i+'th'} device.`,
                    correct: i === 1 ? "helps, is fixing" : i === 2 ? "helps, is fixing" : "helps, is fixing"
                });
            }
        }
        // TYPE 2: Error correction
        else if (ch === 2) {
            const errors = [
                "Nolik is repair the remote control every day.",
                "Simka are fixing the tablet right now.",
                "Papus go to the laboratory every morning.",
                "The Fixies is working inside the computer at the moment.",
                "Grandpa don't know the second rule.",
                "Fire am testing the voltage now.",
                "Masya and Verta is singing a repair song.",
                "Digit always are helping his friends.",
                "Toola doesn't fixing the gadget correctly.",
                "Every Fixie are learning the ordinal numbers."
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. ❌ ERROR CORRECTION: "${errors[i]}" → Write the correct sentence:`,
                    correct: [
                        "Nolik repairs the remote control every day.",
                        "Simka is fixing the tablet right now.",
                        "Papus goes to the laboratory every morning.",
                        "The Fixies are working inside the computer at the moment.",
                        "Grandpa doesn't know the second rule.",
                        "Fire is testing the voltage now.",
                        "Masya and Verta are singing a repair song.",
                        "Digit always helps his friends.",
                        "Toola doesn't fix the gadget correctly.",
                        "Every Fixie learns the ordinal numbers."
                    ][i]
                });
            }
        }
        // TYPE 3: Word order
        else if (ch === 3) {
            const scrambled = [
                "now / is / Papus / the / fixing / microscope",
                "every / Simka / day / helps / Nolik",
                "are / the / repairing / Fixies / fridge / at / the / moment",
                "usually / Verta / measures / voltage / the",
                "is / Grandpa / telling / a / story / right / now",
                "never / Fire / breaks / a / tool",
                "learning / are / the / they / third / rule",
                "always / the / check / Fixies / wires / first",
                "today / is / Digit / a / new / gadget / testing",
                "the / what / repairing / are / you / now / device"
            ];
            const answers = [
                "Papus is fixing the microscope now.",
                "Simka helps Nolik every day.",
                "The Fixies are repairing the fridge at the moment.",
                "Verta usually measures the voltage.",
                "Grandpa is telling a story right now.",
                "Fire never breaks a tool.",
                "They are learning the third rule.",
                "The Fixies always check the wires first.",
                "Digit is testing a new gadget today.",
                "What device are you repairing now?"
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. 📝 WORD ORDER: "${scrambled[i]}" →`,
                    correct: answers[i]
                });
            }
        }
        // TYPE 4: Multiple choice
        else if (ch === 4) {
            const questions = [
                "Simka always _____ (help / helps / is helping) Nolik.",
                "Right now, Papus _____ (repair / repairs / is repairing) the toaster.",
                "The Fixies _____ (work / works / are working) inside the laptop at this moment.",
                "Every morning, Grandpa _____ (tell / tells / is telling) a story.",
                "Listen! Masya _____ (sing / sings / is singing) a repair song.",
                "Fire never _____ (forget / forgets / is forgetting) to check the wires.",
                "Today, Verta _____ (test / tests / is testing) a new device.",
                "The ${ordinal} rule _____ (be / am / is) very important.",
                "Nolik and Simka _____ (play / plays / are playing) with tools right now.",
                "Digit always _____ (fix / fixes / is fixing) three gadgets every week."
            ];
            const answers = ["helps", "is repairing", "are working", "tells", "is singing", "forgets", "is testing", "is", "are playing", "fixes"];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. 🔘 ${questions[i]}`,
                    correct: answers[i]
                });
            }
        }
        // TYPE 5: Choose correct tense (Present Simple or Continuous)
        else if (ch === 5) {
            for (let i = 1; i <= 10; i++) {
                tasks.push({
                    text: `${i}. Every day, Nolik _____ (fix / is fixing) one device. Right now, he _____ (fix / is fixing) the ${i}th gadget.`,
                    correct: "fixes, is fixing"
                });
            }
        }
        // TYPE 6: Question formation
        else if (ch === 6) {
            const statements = [
                "Simka repairs the phone every day.",
                "The Fixies are fixing the refrigerator now.",
                "Papus knows the sixth rule.",
                "Nolik is testing the voltage at the moment.",
                "Grandpa tells stories every evening.",
                "Fire works inside the computer.",
                "Verta is measuring the current right now.",
                "The Fixies help people secretly.",
                "Masya is learning the sixth chapter.",
                "Digit repairs three devices every week."
            ];
            const questions = [
                "How often does Simka repair the phone?",
                "What are the Fixies fixing now?",
                "Who knows the sixth rule?",
                "What is Nolik testing at the moment?",
                "When does Grandpa tell stories?",
                "Where does Fire work?",
                "What is Verta measuring right now?",
                "How do the Fixies help people?",
                "What is Masya learning?",
                "How many devices does Digit repair every week?"
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. ❓ Make a question: "${statements[i]}" →`,
                    correct: questions[i]
                });
            }
        }
        // TYPE 7: Make negative
        else if (ch === 7) {
            const positives = [
                "Simka works every day.",
                "Nolik is fixing the remote control.",
                "The Fixies help people.",
                "Papus knows the seventh rule.",
                "Fire is testing the voltage.",
                "Verta measures the current.",
                "Grandpa tells stories.",
                "Masya is singing a song.",
                "Digit repairs gadgets.",
                "The Fixies are working now."
            ];
            const negatives = [
                "Simka does not work every day.",
                "Nolik is not fixing the remote control.",
                "The Fixies do not help people.",
                "Papus does not know the seventh rule.",
                "Fire is not testing the voltage.",
                "Verta does not measure the current.",
                "Grandpa does not tell stories.",
                "Masya is not singing a song.",
                "Digit does not repair gadgets.",
                "The Fixies are not working now."
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. ❌ Make negative: "${positives[i]}" →`,
                    correct: negatives[i]
                });
            }
        }
        // TYPE 8: Rewrite with ordinal numeral
        else if (ch === 8) {
            for (let i = 1; i <= 10; i++) {
                const ord = i === 1 ? "first" : i === 2 ? "second" : i === 3 ? "third" : i === 4 ? "fourth" : i === 5 ? "fifth" : i === 6 ? "sixth" : i === 7 ? "seventh" : i === 8 ? "eighth" : i === 9 ? "ninth" : "tenth";
                tasks.push({
                    text: `${i}. 🔢 REWRITE using ordinal number: "This is time number ${i} that Simka fixes the tablet." →`,
                    correct: `This is the ${ord} time that Simka fixes the tablet.`
                });
            }
        }
        // TYPE 9: Matching (verb pairs - infinitive to Past Simple)
        else if (ch === 9) {
            const pairs = [
                { inf: "to fix", past: "fixed" },
                { inf: "to repair", past: "repaired" },
                { inf: "to help", past: "helped" },
                { inf: "to work", past: "worked" },
                { inf: "to test", past: "tested" },
                { inf: "to measure", past: "measured" },
                { inf: "to check", past: "checked" },
                { inf: "to learn", past: "learned" },
                { inf: "to clean", past: "cleaned" },
                { inf: "to inspect", past: "inspected" }
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. 🔗 MATCH: Write the Past Simple form of "${pairs[i].inf}" →`,
                    correct: pairs[i].past
                });
            }
        }
        // TYPE 10: Translation (Russian to English - simple phrases)
        else if (ch === 10) {
            const russian = [
                "Фиксики чинят телевизор сейчас.",
                "Симка всегда помогает Нолику.",
                "Папус знает десятое правило.",
                "Огник тестирует напряжение в данный момент.",
                "Верта измеряет ток каждый день.",
                "Дедушка рассказывает историю сейчас.",
                "Фиксики работают внутри компьютера.",
                "Нолик не забывает проверять провода.",
                "Масю поет ремонтную песню.",
                "Диджит чинит три устройства каждую неделю."
            ];
            const english = [
                "The Fixies are fixing the TV now.",
                "Simka always helps Nolik.",
                "Papus knows the tenth rule.",
                "Fire is testing the voltage at the moment.",
                "Verta measures the current every day.",
                "Grandpa is telling a story now.",
                "The Fixies are working inside the computer.",
                "Nolik does not forget to check the wires.",
                "Masya is singing a repair song.",
                "Digit repairs three devices every week."
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. 🇷🇺 TRANSLATE into English: "${russian[i]}" →`,
                    correct: english[i]
                });
            }
        }
        // TYPE 11: Listening/Reading simulation (complete the dialogue)
        else if (ch === 11) {
            const dialogues = [
                "Simka: What _____ you doing? Nolik: I _____ fixing the remote.",
                "Papus: Every day, we _____ (to work) hard. Right now, we _____ (to repair) the fridge.",
                "Fire: I always _____ (to check) the wires first. Verta: And now I _____ (to measure) the voltage.",
                "Grandpa: The eleventh rule _____ (to be) very important. The Fixies _____ (to listen) carefully.",
                "Masya: Listen! I _____ (to sing) a song. Digit: And I _____ (to dance) with a screwdriver.",
                "Nolik: Simka always _____ (to help) me. Simka: And now I _____ (to help) you with this gadget.",
                "Papus: What _____ the Fixies doing? They _____ (to repair) the microwave.",
                "Fire: _____ you working now? Verta: Yes, I _____ testing the current.",
                "Grandpa: Every Fixie _____ (to know) the rules. They _____ (to follow) them right now.",
                "Simka: The eleventh challenge _____ (to be) difficult. Nolik: But we _____ (to try) our best!"
            ];
            const answers = [
                "are, am",
                "work, are repairing",
                "check, am measuring",
                "is, are listening",
                "am singing, am dancing",
                "helps, am helping",
                "are, are repairing",
                "Are, am",
                "knows, are following",
                "is, are trying"
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. 🎧 COMPLETE THE DIALOGUE: "${dialogues[i]}" → Write the missing words:`,
                    correct: answers[i]
                });
            }
        }
        // TYPE 12: Creative sentence building
        else if (ch === 12) {
            const prompts = [
                "Make a sentence using Present Simple with 'Simka' and 'help'",
                "Make a sentence using Present Continuous with 'Nolik' and 'fix'",
                "Make a sentence using 'every day' and 'Papus' and 'work'",
                "Make a sentence using 'right now' and 'Fire' and 'test'",
                "Make a sentence using ordinal 'twelfth' and 'rule'",
                "Make a negative sentence in Present Simple with 'Verta' and 'forget'",
                "Make a question in Present Continuous with 'the Fixies' and 'repair'",
                "Make a sentence using 'always' and 'Grandpa' and 'tell'",
                "Make a sentence using 'at the moment' and 'Masya' and 'sing'",
                "Make a sentence using 'never' and 'Digit' and 'break'"
            ];
            // Flexible answers - any reasonable sentence works, we'll check for key elements
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. ✏️ ${prompts[i]}`,
                    correct: "flexible", // special marker
                    flexible: true,
                    keywords: prompts[i].toLowerCase()
                });
            }
        }
        // TYPE 13: Final mixed review (all types in one chapter)
        else if (ch === 13) {
            const mixed = [
                { text: "Fill in: The Fixies always _____ (to work) hard. Right now, they _____ (to repair) the ${ordinal} device.", correct: "work, are repairing" },
                { text: "Correct the error: 'Simka are fixing the phone.'", correct: "Simka is fixing the phone." },
                { text: "Word order: 'now / are / what / you / fixing'", correct: "What are you fixing now?" },
                { text: "Choose: Nolik (help / helps / is helping) Simka every day.", correct: "helps" },
                { text: "Make negative: 'The Fixies know the thirteenth rule.'", correct: "The Fixies do not know the thirteenth rule." },
                { text: "Make question: 'Papus is teaching the final lesson.'", correct: "What is Papus teaching?" },
                { text: "Rewrite with ordinal: 'This is time number 13 that we fix this.'", correct: "This is the thirteenth time that we fix this." },
                { text: "Translate: 'Фиксики празднуют сейчас.'", correct: "The Fixies are celebrating now." },
                { text: "Complete: Grandpa always _____ (to say) the truth. Right now, he _____ (to speak) about the final rule.", correct: "says, is speaking" },
                { text: "Make a sentence with 'always' and 'help' and 'Fixies'", correct: "flexible", flexible: true }
            ];
            for (let i = 0; i < 10; i++) {
                tasks.push({
                    text: `${i+1}. ${mixed[i].text}`,
                    correct: mixed[i].correct,
                    flexible: mixed[i].flexible || false
                });
            }
        }
        
        return tasks;
    }
    
    // Build chapters
    const chaptersData = [];
    for (let ch = 1; ch <= 13; ch++) {
        chaptersData.push({
            id: ch,
            ordinal: ordinalNames[ch],
            story: storyThemes[ch-1],
            tasks: generateTasksForChapter(ch),
            typeName: getTypeName(ch)
        });
    }
    
    function getTypeName(ch) {
        const names = {
            1: "✍️ Fill in the Blanks",
            2: "🔍 Error Correction",
            3: "📝 Word Order",
            4: "🔘 Multiple Choice",
            5: "⏱️ Tense Choice",
            6: "❓ Question Formation",
            7: "❌ Make Negative",
            8: "🔢 Ordinal Rewrite",
            9: "🔗 Verb Matching",
            10: "🇷🇺 Translation",
            11: "🎧 Complete Dialogue",
            12: "✏️ Creative Sentences",
            13: "🎯 Final Mixed Review"
        };
        return names[ch] || "Grammar Task";
    }
    
    // State
    let userAnswers = [];
    function initState() {
        const state = [];
        for (let c = 0; c < chaptersData.length; c++) {
            const taskState = [];
            for (let t = 0; t < chaptersData[c].tasks.length; t++) {
                taskState.push({ userValue: "", isCorrect: false });
            }
            state.push(taskState);
        }
        return state;
    }
    userAnswers = initState();
    
    let currentChapter = 0;
    
    function normalizeAnswer(ans) {
        return ans.trim().toLowerCase().replace(/\s+/g, ' ').replace(/[?!.,;:]/g, '').trim();
    }
    
    function checkTask(chIdx, taskIdx, inputValue) {
        const task = chaptersData[chIdx].tasks[taskIdx];
        let isMatch = false;
        
        if (task.flexible) {
            // For creative tasks, accept any non-empty answer
            isMatch = inputValue.trim().length > 5;
        } else {
            const userNorm = normalizeAnswer(inputValue);
            const expectedNorm = normalizeAnswer(task.correct);
            isMatch = (userNorm === expectedNorm);
        }
        
        userAnswers[chIdx][taskIdx].userValue = inputValue;
        userAnswers[chIdx][taskIdx].isCorrect = isMatch;
        updateSingleFeedback(chIdx, taskIdx);
        updateTotalScore();
        updateChapterProgress(chIdx);
    }
    
    function updateSingleFeedback(chIdx, taskIdx) {
        const container = document.getElementById(`task-${chIdx}-${taskIdx}`);
        if (!container) return;
        const feedbackSpan = container.querySelector('.feedback-icon');
        const ans = userAnswers[chIdx][taskIdx];
        if (ans.isCorrect) {
            feedbackSpan.innerHTML = '✅';
            feedbackSpan.className = 'feedback-icon correct-feedback';
        } else if (ans.userValue !== "") {
            feedbackSpan.innerHTML = '❌';
            feedbackSpan.className = 'feedback-icon wrong-feedback';
        } else {
            feedbackSpan.innerHTML = '⚙️';
            feedbackSpan.className = 'feedback-icon';
        }
        const inp = container.querySelector('.answer-input');
        if (inp) {
            if (ans.isCorrect) { inp.style.borderColor = "#2ecc71"; inp.style.backgroundColor = "#eaffea"; }
            else if (ans.userValue !== "") { inp.style.borderColor = "#e67e22"; inp.style.backgroundColor = "#fff0e0"; }
            else { inp.style.borderColor = "#cfb584"; inp.style.backgroundColor = "white"; }
        }
    }
    
    function updateTotalScore() {
        let totalCorrect = 0, totalTasks = 0;
        for (let c = 0; c < userAnswers.length; c++) {
            for (let t = 0; t < userAnswers[c].length; t++) {
                totalTasks++;
                if (userAnswers[c][t].isCorrect) totalCorrect++;
            }
        }
        document.getElementById('globalScoreSpan').innerHTML = `${totalCorrect} / ${totalTasks} correct`;
    }
    
    function updateChapterProgress(chIdx) {
        const progSpan = document.getElementById(`progress-ch-${chIdx}`);
        if (!progSpan) return;
        let correct = 0;
        const total = userAnswers[chIdx].length;
        for (let t = 0; t < total; t++) if (userAnswers[chIdx][t].isCorrect) correct++;
        progSpan.innerText = `📖 ${correct}/${total} correct`;
    }
    
    function checkAllInChapter(chIdx) {
        for (let t = 0; t < chaptersData[chIdx].tasks.length; t++) {
            const inp = document.getElementById(`input-${chIdx}-${t}`);
            if (inp) checkTask(chIdx, t, inp.value);
        }
        updateChapterProgress(chIdx);
        updateTotalScore();
    }
    
    function resetAllChapters() {
        userAnswers = initState();
        for (let c = 0; c < chaptersData.length; c++) {
            for (let t = 0; t < chaptersData[c].tasks.length; t++) {
                const inpField = document.getElementById(`input-${c}-${t}`);
                if (inpField) inpField.value = "";
                updateSingleFeedback(c, t);
            }
            updateChapterProgress(c);
        }
        updateTotalScore();
    }
    
    function renderChapter(chIdx) {
        const container = document.getElementById('storyPages');
        const chapter = chaptersData[chIdx];
        
        let tasksHtml = '';
        for (let t = 0; t < chapter.tasks.length; t++) {
            const task = chapter.tasks[t];
            const ansState = userAnswers[chIdx][t];
            const feedbackIcon = ansState.isCorrect ? '✅' : (ansState.userValue !== "" ? '❌' : '⚙️');
            const feedbackClass = ansState.isCorrect ? 'correct-feedback' : (ansState.userValue !== "" ? 'wrong-feedback' : '');
            
            tasksHtml += `
                <div class="task-item" id="task-${chIdx}-${t}">
                    <div class="task-question">${task.text}</div>
                    <div class="answer-area">
                        <input type="text" class="answer-input" id="input-${chIdx}-${t}" placeholder="Type your answer here..." value="${escapeHtml(ansState.userValue)}">
                        <button class="check-btn-single" data-ch="${chIdx}" data-task="${t}">✔️ Check</button>
                        <span class="feedback-icon ${feedbackClass}">${feedbackIcon}</span>
                    </div>
                </div>
            `;
        }
        
        const correctCount = userAnswers[chIdx].filter(v=>v.isCorrect).length;
        const totalTasks = chapter.tasks.length;
        const html = `
            <div class="chapter-content active-chapter" id="chapter-${chIdx}">
                <div class="story-text">
                    📖 <strong>Chapter ${chapter.id}: ${chapter.ordinal} Adventure</strong><br>
                    ${chapter.story}
                </div>
                <div class="exercise-section">
                    <div class="exercise-title">
                        🔧 ${chapter.ordinal} Challenge 
                        <span class="task-type-badge">${chapter.typeName}</span>
                    </div>
                    <div class="tasks-container">
                        ${tasksHtml}
                    </div>
                    <div class="exercise-footer">
                        <span class="exercise-progress" id="progress-ch-${chIdx}">📖 ${correctCount}/${totalTasks} correct</span>
                        <button class="check-all-ex" data-chapter="${chIdx}">🔍 Check all in chapter</button>
                    </div>
                </div>
            </div>
        `;
        container.innerHTML = html;
        
        for (let t = 0; t < chapter.tasks.length; t++) {
            const btn = document.querySelector(`.check-btn-single[data-ch="${chIdx}"][data-task="${t}"]`);
            if (btn) {
                btn.addEventListener('click', () => {
                    const inp = document.getElementById(`input-${chIdx}-${t}`);
                    if (inp) checkTask(chIdx, t, inp.value);
                });
            }
            const inp = document.getElementById(`input-${chIdx}-${t}`);
            if (inp) {
                inp.addEventListener('keypress', (ev) => {
                    if (ev.key === 'Enter') checkTask(chIdx, t, inp.value);
                });
            }
        }
        const checkAllBtn = document.querySelector(`.check-all-ex[data-chapter="${chIdx}"]`);
        if (checkAllBtn) checkAllBtn.addEventListener('click', () => checkAllInChapter(chIdx));
    }
    
    function escapeHtml(str) { if(!str) return ''; return str.replace(/[&<>]/g, m => m==='&'?'&amp;':m==='<'?'&lt;':'&gt;'); }
    
    function buildNav() {
        const navDiv = document.getElementById('chapterNav');
        navDiv.innerHTML = '';
        for (let i = 0; i < chaptersData.length; i++) {
            const btn = document.createElement('button');
            btn.textContent = `${chaptersData[i].id}. ${chaptersData[i].ordinal}`;
            btn.classList.add('chapter-btn');
            if (i === currentChapter) btn.classList.add('active');
            btn.addEventListener('click', () => {
                currentChapter = i;
                renderChapter(currentChapter);
                document.querySelectorAll('.chapter-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
            });
            navDiv.appendChild(btn);
        }
    }
    
    buildNav();
    renderChapter(currentChapter);
    updateTotalScore();
    document.getElementById('globalResetBtn').addEventListener('click', () => {
        resetAllChapters();
        renderChapter(currentChapter);
        updateTotalScore();
    });
</script>
</body>
</html>
