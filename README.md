html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Imposter Badini - Ultimate Version</title>
    <style>
        /* رێکخستنا گشتی */
        * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
        
        body {
            font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: #0f0f0f url('https://images.unsplash.com/photo-1550684848-fac1c5b4e853?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80') no-repeat center center fixed;
            background-size: cover;
            color: white;
            margin: 0;
            padding: 15px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
        }

        .container {
            background: rgba(0, 0, 0, 0.88);
            width: 100%;
            max-width: 390px;
            padding: 25px;
            border-radius: 25px;
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid rgba(255,255,255,0.08);
            box-shadow: 0 15px 40px rgba(0,0,0,0.6);
            margin-top: 15px;
        }

        h1 { 
            color: #2ecc71; 
            text-align: center; 
            font-size: 26px; 
            margin-bottom: 20px; 
            text-shadow: 0 3px 6px rgba(0,0,0,0.4);
            letter-spacing: 1px;
        }

        /* فۆرم و ئینپوت */
        input, select {
            width: 100%;
            height: 52px;
            padding: 12px;
            border-radius: 14px;
            border: 1px solid #333;
            font-size: 16px;
            margin-bottom: 12px;
            background: rgba(255, 255, 255, 0.95);
            color: #000;
            outline: none;
            font-weight: 500;
        }

        button {
            width: 100%;
            height: 52px;
            border-radius: 14px;
            border: none;
            font-weight: 800;
            font-size: 18px;
            cursor: pointer;
            margin-bottom: 10px;
            transition: all 0.1s;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 0 rgba(0,0,0,0.2);
        }

        button:active { transform: translateY(2px); box-shadow: none; }

        .add-btn { background: #27ae60; color: white; }
        .start-btn { background: #e67e22; color: white; margin-top: 10px; }
        .reset-btn { background: #c0392b; color: white; margin-top: 20px; }
        .next-btn { background: #3498db; color: white; }

        /* لیستا یاریزانان */
        .player-list { 
            background: rgba(255,255,255,0.05); 
            border-radius: 14px; 
            margin-bottom: 15px; 
            max-height: 180px; 
            overflow-y: auto; 
            border: 1px solid rgba(255,255,255,0.05);
        }

        .player-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 15px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            font-size: 16px;
        }

        .delete-icon { 
            color: #ff5252; 
            font-weight: bold; 
            padding: 5px; 
            cursor: pointer;
            font-size: 20px;
        }

        /* ستایلێ کارتا پەیڤێ - دیزاینا نوی */
        .card-display {
            background: #f1c40f;
            color: #2c3e50;
            min-height: 180px;
            border-radius: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 25px 0;
            text-align: center;
            padding: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.25);
            cursor: pointer;
            transition: background 0.3s;
        }

        .word-ku { font-size: 32px; font-weight: 900; margin-bottom: 5px; line-height: 1.2; }
        .word-en { font-size: 18px; font-weight: 500; opacity: 0.7; font-family: sans-serif; letter-spacing: 0.5px; }
        
        .hidden { display: none !important; }
    </style>
</head>
<body>

<div class="container">
    <div id="setup-screen">
        <h1>🕵️‍♂️ یارییا خائین</h1>
        
        <select id="category-select">
            <option value="تەپاپێ">⚽ تەپاپێ (Football)</option>
            <option value="کەسایەتی">👤 کەسایەتی (Famous People)</option>
            <option value="تشتێن_ناڤمال">🏠 تشتێن مالێ (Household)</option>
            <option value="خوارن">🍕 خوارن (Food)</option>
            <option value="ئاژەڵ">🦁 ئاژەڵ (Animals)</option>
            <option value="باژێر">🌍 باژێر و وەڵات (Places)</option>
            <option value="تڕۆمبێل">🚗 تڕۆمبێل (Cars)</option>
            <option value="کار">🔨 کار و پیشە (Jobs)</option>
            <option value="بەرنامە">📱 بەرنامە (Apps & Games)</option>
            <option value="تەکنەلۆژیا">💻 تەکنەلۆژیا (Tech & Tools)</option>
            <option value="Random">🎲 هەمی تێکەل (Random)</option>
        </select>

        <div style="display: flex; gap: 8px;">
            <input type="text" id="player-name" placeholder="ناڤێ یاریزانی..." enterkeyhint="done" style="margin-bottom: 0;">
            <button type="button" class="add-btn" id="add-btn-id" style="width: 80px; margin-bottom: 0;">+</button>
        </div>
        <p style="font-size: 12px; color: #aaa; margin-top: 5px; text-align: right;">ناڤێ بنڤیسە و پاشێ (+) لێ بدە</p>

        <div id="player-list-ui" class="player-list"></div>
        
        <button id="start-btn" class="start-btn hidden">دەستپێکرن ▶️</button>
    </div>

    <div id="game-screen" class="hidden">
        <h2 id="turn-name" style="color: #f1c40f; text-align: center; font-size: 24px;"></h2>
        <p style="text-align: center; opacity: 0.7; font-size: 14px; margin-top: -10px;">مۆبایلێ بدە ڤی کەسی و کلیک ل کارتێ بکە</p>
        
        <div id="card" class="card-display">
            <span class="word-ku">نیشان بدە 👁️</span>
        </div>
        
        <button id="next-player-btn" class="next-btn hidden">یێ دی لێ بدەت ⏭️</button>
        
        <div id="finish-area" class="hidden">
            <h3 style="color:#2ecc71; text-align:center; font-size: 26px;">هەمییان دیت! ✅</h3>
            <p style="text-align: center; color: #ccc;">نۆکە دەست ب گەنگەشێ بکەن...</p>
            <button class="reset-btn" id="reset-btn-id">دوبارە یاری بکە 🔄</button>
        </div>
    </div>
</div>

<script>
    /* داتابەیسا مەزن (The Massive Database)
       Format: "Kurdish|English"
    */
    const rawData = {
        "تەپاپێ": [
            "Messi|Messi", "Ronaldo|Ronaldo", "Neymar|Neymar", "Mbappe|Mbappe", "Haaland|Haaland", "Salah|Salah", "Benzema|Benzema", "Vinicius|Vinicius",
            "Bellingham|Bellingham", "Lewandowski|Lewandowski", "Lamine Yamal|Lamine Yamal", "Pedri|Pedri", "Gavi|Gavi", "De Bruyne|De Bruyne", 
            "Harry Kane|Harry Kane", "Neuer|Neuer", "Ter Stegen|Ter Stegen", "Courtois|Courtois", "Alisson|Alisson", "Ederson|Ederson", "Modric|Modric",
            "Kroos|Kroos", "Ramos|Ramos", "Zidane|Zidane", "Maradona|Maradona", "Pele|Pele", "Ronaldinho|Ronaldinho", "R9|Ronaldo Nazario",
            "Beckham|Beckham", "Xavi|Xavi", "Iniesta|Iniesta", "Buffon|Buffon", "Casillas|Casillas", "Ibrahimovic|Zlatan",
            "Real Madrid|Real Madrid", "Barcelona|Barcelona", "Man City|Man City", "Liverpool|Liverpool", "Bayern Munich|Bayern Munich", 
            "PSG|PSG", "Man United|Man United", "Arsenal|Arsenal", "Chelsea|Chelsea", "Juventus|Juventus", "AC Milan|AC Milan", "Inter Milan|Inter Milan", "Dortmund|Dortmund",
            "نادی زاخۆ|Zakho SC", "نادی دهۆک|Duhok SC", "نادی هەولێر|Erbil SC", "هەڵبژاردێ عیراقێ|Iraq National Team", "هەڵبژاردێ بەرازیل|Brazil", 
            "هەڵبژاردێ ئەرجەنتین|Argentina", "هەڵبژاردێ ئەڵمانیا|Germany", "هەڵبژاردێ فەرەنسا|France", "هەڵبژاردێ ئیسپانیا|Spain",
            "گۆڵچی|Goalkeeper", "حەکەم|Referee", "یاریگەهـ|Stadium", "کۆپا ئەمریکا|Copa America", "مۆندیال|World Cup", "ئۆفساید|Offside", 
            "پەنالتی|Penalty", "کۆرنەر|Corner", "کارتا سۆر|Red Card", "کارتا زەر|Yellow Card", "ڕاهێنەر|Coach", "تەپا پێ|Ball"
        ],
        "کەسایەتی": [
            "Charles Oliveira|Charles Oliveira", "Elon Musk|Elon Musk", "The Rock|The Rock", "Khabib|Khabib", "Jackie Chan|Jackie Chan", 
            "MrBeast|MrBeast", "Spider-Man|Spider-Man", "Batman|Batman", "Superman|Superman", "Iron Man|Iron Man", "Tom Cruise|Tom Cruise", 
            "Justin Bieber|Justin Bieber", "Eminem|Eminem", "Conor McGregor|Conor McGregor", "Mike Tyson|Mike Tyson", "Muhammad Ali|Muhammad Ali", 
            "Bruce Lee|Bruce Lee", "Donald Trump|Donald Trump", "Joe Biden|Joe Biden", "Putin|Putin", "Zelensky|Zelensky", "Kim Jong Un|Kim Jong Un", 
            "Obama|Obama", "Mr. Bean|Mr. Bean", "Steve Jobs|Steve Jobs", "Bill Gates|Bill Gates", "Mark Zuckerberg|Mark Zuckerberg",
            "Johnny Depp|Johnny Depp", "Will Smith|Will Smith", "Harry Potter|Harry Potter", "John Wick|John Wick", "Undertaker|Undertaker", 
            "John Cena|John Cena", "Mario|Mario", "SpongeBob|SpongeBob", "Tom & Jerry|Tom & Jerry", "Joker|Joker", "Deadpool|Deadpool",
            "Thor|Thor", "Captain America|Captain America", "Hulk|Hulk", "Thanos|Thanos", "Michael Jackson|Michael Jackson", "Shakira|Shakira",
            "Adele|Adele", "Saddam Hussein|Saddam Hussein", "Adolf Hitler|Hitler", "Einstein|Einstein", "Tesla|Nikola Tesla", "Edison|Thomas Edison"
        ],
        "تشتێن_ناڤمال": [
            "کورسی|Chair", "مێز|Table", "تەلەفزیۆن|TV", "سەلاجە|Fridge", "سپلیت|AC", "پەردە|Curtain", "کەوچک|Spoon", "چەتاڵ|Fork", 
            "قاپ|Plate", "پەرداخ|Glass", "مەنجەڵ|Pot", "فڕن|Oven", "غەسالە|Washing Machine", "جارۆکە|Broom", "کۆمپیوتەر|Computer", 
            "مۆبایل|Mobile", "ئێستیکان|Tea Glass", "بەتانی|Blanket", "بۆری|Pipe", "ئاڤدەست|Toilet", "دەوشەک|Mattress", "پێنجەرە|Window", 
            "دەرگەهـ|Door", "خەلات|Mixer", "مەکتەبە|Bookshelf", "سۆپا|Heater", "پانیکە|Fan", "شەحن|Charger", "هێدفۆن|Headphones", 
            "کلیل|Key", "قوفڵ|Lock", "چەرخ|Lighter", "خاولی|Towel", "سابین|Soap", "شامپۆ|Shampoo", "تەشت|Basin", "سەتڵ|Bucket", 
            "چەکوچ|Hammer", "بڕغی|Screw", "دەزی|Thread", "دەرزیک|Needle", "مەقەست|Scissors", "ئاوێنە|Mirror", "شانە|Comb", 
            "فێر|Hair Iron", "مکینا تراشێ|Shaver", "گڵۆپ|Bulb", "وایفای|Wi-Fi Router", "سەبەتە|Basket", "زەنگ|Bell"
        ],
        "خوارن": [
            "یاپراخ|Dolma", "کفتە|Kufta", "پیزا|Pizza", "بەرگر|Burger", "بریانی|Biryani", "کباب|Kebab", "ساڤار|Bulgur", "شۆربە|Soup", 
            "شیش کباب|Shish Kebab", "فەلافل|Falafel", "مەقەلۆبە|Maqluba", "برنج|Rice", "ماسیا برژى|Grilled Fish", "مریشک|Chicken", 
            "پەتاتە|Potato", "زەڵاتە|Salad", "ماست|Yogurt", "کولا|Cola", "چای|Tea", "قەهوە|Coffee", "ئاڤ|Water", "دۆلمە|Dolma", 
            "سەر و پێ|Pacha", "باجلە|Broad Beans", "نیسک|Lentils", "نۆک|Chickpeas", "لۆبی|Beans", "قەلی|Fried Meat", "تەشریب|Tashreeb", 
            "ئیندوومی|Indomie", "مەعکەرۆنی|Pasta", "شامی|Watermelon", "باقلاوە|Baklava", "کولێچە|Kleicha", "کێک|Cake", "دۆندرمە|Ice Cream", 
            "هەنار|Pomegranate", "سێڤ|Apple", "تڕی|Grapes", "خەیار|Cucumber", "تەماتە|Tomato", "پیڤاز|Onion", "سیر|Garlic", "نان|Bread", 
            "هێک|Egg", "پەنیر|Cheese", "کەرە|Butter", "موز|Banana", "پرتەقال|Orange", "لەیمون|Lemon", "فراولە|Strawberry", "گێلاس|Cherry",
            "خوێ|Salt", "شەکر|Sugar", "بیبەر|Pepper", "زەیتوون|Olive", "خورمە|Date", "گوێز|Walnut", "باوی|Almond", "فستەق|Pistachio"
        ],
        "ئاژەڵ": [
            "شێر|Lion", "پڵنگ|Tiger", "فیل|Elephant", "کەرۆشک|Rabbit", "پێشی|Cat", "سە|Dog", "ئەسپ|Horse", "میمیک|Monkey", "کێسەل|Turtle", 
            "مار|Snake", "گورگ|Wolf", "رێڤی|Fox", "ورچ|Bear", "چێڵ|Cow", "بزن|Goat", "مەهـ|Sheep", "کەڵەشێر|Rooster", "کەفۆک|Pigeon", 
            "دایناسۆر|Dinosaur", "نەهەنگ|Whale", "قورقورک|Frog", "پەز|Sheep", "مریشک|Hen", "مێش|Fly", "پێسی|Mosquito", "زەرافە|Giraffe", 
            "کەنگەر|Kangaroo", "تیمساح|Crocodile", "قرژال|Crab", "عەقرەب|Scorpion", "هەسپێ ئاڤێ|Hippo", "کەر|Donkey", "هێشتر|Camel", 
            "کوچک|Puppy", "پاق|Duck", "قەل|Turkey", "چەقەل|Jackal", "مایین|Mare", "بالندە|Bird", "کەو|Partridge", "باز|Falcon", 
            "کوتر|Dove", "مێری|Ant", "پەپوولە|Butterfly", "زێبە|Zebra", "گەرگەدەن|Rhino", "قرش|Shark", "دۆلفین|Dolphin", "ئەختەبوت|Octopus"
        ],
        "باژێر": [
            "دهۆک|Duhok", "هەولێر|Erbil", "سلێمانی|Sulaymaniyah", "زاخۆ|Zakho", "ئامێدی|Amedi", "ئاکرێ|Akra", "بەغدا|Baghdad", 
            "کەرکوک|Kirkuk", "ئیستەنبوڵ|Istanbul", "دوبای|Dubai", "پاریس|Paris", "لەندەن|London", "نیویۆرک|New York", "مەککە|Mecca", 
            "مەدینە|Medina", "ئەڵمانیا|Germany", "تورکیا|Turkey", "ئەمریکا|USA", "کوردستان|Kurdistan", "بەرازیل|Brazil", "ئەرجەنتین|Argentina", 
            "شێلادزێ|Sheladze", "سێمێل|Semel", "سۆران|Soran", "هەڵەبجە|Halabja", "موسڵ|Mosul", "بەسرە|Basra", "چین|China", "یابان|Japan", 
            "ڕوسیا|Russia", "کەنەدا|Canada", "ئوسترالیا|Australia", "هندستان|India", "میسر|Egypt", "بەردەرەش|Bardarash", "شەقلاوە|Shaqlawa", 
            "بەحرکە|Bahrka", "رۆما|Rome", "بەرلین|Berlin", "تۆکیۆ|Tokyo", "مەسکەو|Moscow", "ئیسپانیا|Spain", "ئیتالیا|Italy", "فەرەنسا|France"
        ],
        "تڕۆمبێل": [
            "BMW|BMW", "Mercedes|Mercedes", "Toyota|Toyota", "Nissan|Nissan", "Ford|Ford", "Hyundai|Hyundai", "Kia|Kia", "Land Cruiser|Land Cruiser", 
            "Hilux|Hilux", "Patrol|Patrol", "Sunny|Sunny", "Optima|Optima", "Elantra|Elantra", "Avalon|Avalon", "Camry|Camry", "G-Class|G-Class", 
            "Range Rover|Range Rover", "Ferrari|Ferrari", "Lamborghini|Lamborghini", "Bugatti|Bugatti", "Tesla|Tesla", "Jeep|Jeep", "Chevrolet|Chevrolet", 
            "تەکسى|Taxi", "پاس|Bus", "لۆری|Truck", "تڕێلە|Trailer", "ماتۆڕ|Motorcycle", "پایسکل|Bicycle", "تەیارە|Airplane", "قیتار|Train", 
            "کەشتی|Ship", "ئەمبۆلانس|Ambulance", "سەیارا پۆلیسا|Police Car", "شۆفڵ|Shovel", "ڕافیعە|Forklift", "تایەر|Tire", "گێڕ|Gear", 
            "ئیستۆپ|Brake", "بەزین|Petrol", "غاز|Gas", "دیزڵ|Diesel", "گزۆز|Exhaust", "جام|Glass", "سکان|Steering Wheel"
        ],
        "کار": [
            "دکتۆر|Doctor", "مامۆستا|Teacher", "ئەندازیار|Engineer", "پۆلیس|Police", "پێشمەرگە|Peshmerga", "ئاسایش|Security", "حەلاق|Barber", 
            "شۆفێر|Driver", "فیتەر|Mechanic", "وەستایێ کەهرەبێ|Electrician", "وەستایێ خانیێ|Builder", "پارێزەر|Lawyer", "دادوەر|Judge", 
            "بازرگان|Businessman", "فرۆشیار|Seller", "نەجار|Carpenter", "خەیات|Tailor", "نانپێژ|Baker", "قەساب|Butcher", "فڕۆکەڤان|Pilot", 
            "یاریزان|Player", "رۆژنامەڤان|Journalist", "وەرزێڕ|Farmer", "ماسیگر|Fisherman", "ئاگرکوژ|Firefighter", "پەرستار|Nurse", 
            "دەرمانساز|Pharmacist", "فۆتۆگرافەر|Photographer", "شێف|Chef", "گارسۆن|Waiter", "وەرگێڕ|Translator", "نوڤیسەر|Writer", 
            "گۆرانیبێژ|Singer", "ئەکتەر|Actor", "مەڵا|Mullah", "سەرباز|Soldier", "رەسام|Painter"
        ],
        "بەرنامە": [
            "TikTok|TikTok", "Instagram|Instagram", "Snapchat|Snapchat", "Facebook|Facebook", "YouTube|YouTube", "WhatsApp|WhatsApp", 
            "Viber|Viber", "Telegram|Telegram", "PUBG|PUBG", "Free Fire|Free Fire", "Call of Duty|Call of Duty", "FIFA|FIFA", "Clash of Clans|Clash of Clans", 
            "Ludo|Ludo", "Google|Google", "Netflix|Netflix", "ChatGPT|ChatGPT", "Gemini|Gemini", "Kurdistan 24|Kurdistan 24", "Rudaw|Rudaw", 
            "FastPay|FastPay", "Zain Cash|Zain Cash", "Maps|Maps", "Weather|Weather", "Calculator|Calculator", "Camera|Camera", "Gallery|Gallery",
            "App Store|App Store", "Play Store|Play Store", "Twitter|X (Twitter)", "Discord|Discord", "Zoom|Zoom", "Spotify|Spotify"
        ],
        "تەکنەلۆژیا": [
            "لاپتۆپ|Laptop", "ئایپاد|iPad", "تەباخ|Stove", "پلایستەیشن|PlayStation", "ئێکس بۆکس|Xbox", "ماوس|Mouse", "کیبۆرد|Keyboard", 
            "فلاش|Flash Drive", "هارد|Hard Drive", "کامیرە|Camera", "درۆن|Drone", "ڕۆبۆت|Robot", "سەتەلایت|Satellite", "ڕادێۆ|Radio", 
            "باتری|Battery", "وایەر|Wire", "پلاک|Plug", "سێرڤەر|Server", "ئینتەرنێت|Internet", "شاشە|Screen", "مایکرۆفۆن|Microphone", 
            "دەنگ|Sound", "بلوتوث|Bluetooth", "سیمکارت|SIM Card"
        ]
    };

    let players = [];
    let gameData = { imposterIndex: -1, wordKu: "", wordEn: "", currentIndex: 0 };

    // 1. فۆنکشنا زێدەکرنێ (Event Listener for iPhone reliability)
    const addBtn = document.getElementById('add-btn-id');
    const inputField = document.getElementById('player-name');

    // چارەسەرییا کێشەیا کلیکێ ل ئایفۆنێ
    ['click', 'touchstart'].forEach(evt => {
        addBtn.addEventListener(evt, function(e) {
            if(e.cancelable) e.preventDefault(); // رێگری ل دووبارە کلیکێ
            addPlayerLogic();
        }, {passive: false});
    });

    // زێدەکرن ب دوکمەیا Enter
    inputField.addEventListener("keypress", function(event) {
        if (event.key === "Enter") {
            event.preventDefault();
            addPlayerLogic();
        }
    });

    function addPlayerLogic() {
        const name = inputField.value.trim();
        if (name) {
            players.push(name);
            inputField.value = "";
            renderPlayers();
            inputField.focus();
        }
    }

    function renderPlayers() {
        const list = document.getElementById('player-list-ui');
        list.innerHTML = players.map((p, i) => `
            <div class="player-item">
                <span>${i + 1}. ${p}</span>
                <span class="delete-icon" onclick="removePlayer(${i})">✖</span>
            </div>
        `).join('');
        
        const startBtn = document.getElementById('start-btn');
        if (players.length >= 3) {
            startBtn.classList.remove('hidden');
        } else {
            startBtn.classList.add('hidden');
        }
    }

    window.removePlayer = function(i) {
        players.splice(i, 1);
        renderPlayers();
    };

    // 2. دەستپێکرنا یارییێ
    document.getElementById('start-btn').addEventListener('click', function() {
        const cat = document.getElementById('category-select').value;
        let list = [];
        
        if (cat === "Random") {
            // تێکەڵکرنا هەمی کەتیگۆرییان
            Object.values(rawData).forEach(arr => list.push(...arr));
        } else {
            list = rawData[cat];
        }
        
        // هەلبژارتنا پەیڤێ (Random)
        const rawSelection = list[Math.floor(Math.random() * list.length)];
        // جوداکرنا کوردی و ئینگلیزی (Split by |)
        const splitWord = rawSelection.split('|');
        gameData.wordKu = splitWord[0];
        gameData.wordEn = splitWord[1];

        gameData.imposterIndex = Math.floor(Math.random() * players.length);
        gameData.currentIndex = 0;

        document.getElementById('setup-screen').classList.add('hidden');
        document.getElementById('game-screen').classList.remove('hidden');
        document.getElementById('finish-area').classList.add('hidden');
        
        showTurn();
    });

    function showTurn() {
        document.getElementById('turn-name').innerText = "نۆکا ( " + players[gameData.currentIndex] + " )";
        const card = document.getElementById('card');
        card.innerHTML = '<span class="word-ku" style="font-size:24px">نیشان بدە 👁️</span>';
        card.style.background = "#f1c40f";
        card.style.color = "#2c3e50";
        document.getElementById('next-player-btn').classList.add('hidden');
    }

    // 3. نیشاندانا کارتێ
    document.getElementById('card').addEventListener('click', function() {
        const card = this;
        // ئەگەر کارت یێ ڤەکری بیت، راوەستە
        if (card.style.background === "rgb(231, 76, 60)" || card.style.background === "rgb(46, 204, 113)") return;

        if (gameData.currentIndex === gameData.imposterIndex) {
            card.innerHTML = `
                <span class="word-ku">🤫 تو خائینی!</span>
                <span class="word-en">(You are the Imposter)</span>
            `;
            card.style.background = "#e74c3c"; // Red
            card.style.color = "white";
        } else {
            card.innerHTML = `
                <span class="word-ku">${gameData.wordKu}</span>
                <span class="word-en">(${gameData.wordEn})</span>
            `;
            card.style.background = "#2ecc71"; // Green
            card.style.color = "white";
        }
        
        if (gameData.currentIndex < players.length - 1) {
            document.getElementById('next-player-btn').classList.remove('hidden');
        } else {
            document.getElementById('finish-area').classList.remove('hidden');
        }
    });

    document.getElementById('next-player-btn').addEventListener('click', function() {
        gameData.currentIndex++;
        showTurn();
    });

    // 4. Reset (Soft Reset - Keep Names)
    document.getElementById('reset-btn-id').addEventListener('click', function() {
        document.getElementById('game-screen').classList.add('hidden');
        document.getElementById('setup-screen').classList.remove('hidden');
        gameData.imposterIndex = -1;
        gameData.wordKu = "";
        gameData.wordEn = "";
        gameData.currentIndex = 0;
    });

</script>

</body>
</html>
