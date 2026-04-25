
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Uzum Tezkor - Master with Exact Photo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root { --uzum-purple: #7000ff; }
        body { 
            background-color: #1f2937; display: flex; justify-content: center; align-items: center; 
            min-height: 100vh; margin: 0; font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        }

        .iphone-mockup {
            width: 430px; height: 932px; background-color: #f9fafb;
            border: 14px solid #000000; border-radius: 55px; position: relative;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5), inset 0 0 0 2px #374151;
            overflow: hidden; transform: scale(0.85); transform-origin: top center;
        }

        .dynamic-island { position: absolute; top: 12px; left: 50%; transform: translateX(-50%); width: 125px; height: 35px; background-color: #000; border-radius: 20px; z-index: 200; }
        .status-bar { position: absolute; top: 0; left: 0; right: 0; height: 50px; display: flex; justify-content: space-between; padding: 16px 30px 0; font-size: 15px; font-weight: 600; color: #000; z-index: 199; pointer-events: none; }
        .home-indicator { position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%); width: 140px; height: 5px; background-color: #000; border-radius: 10px; z-index: 201; }

        .app-content { height: 100%; overflow-y: auto; padding-top: 50px; padding-bottom: 90px; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Анимации */
        .fade-in { animation: fadeIn 0.2s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        
        /* Постоянная пульсация бейджа НОВОЕ */
        .pulse-badge { animation: pulse 2s infinite; }
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7); }
            70% { box-shadow: 0 0 0 6px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        .chat-transition { transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1); }

        /* Нижнее меню */
        .bottom-nav { position: absolute; bottom: 0; left: 0; width: 100%; background: white; border-top: 1px solid #f3f4f6; padding-bottom: 25px; z-index: 90; }
        .tab-active { color: var(--uzum-purple); }
        .tab-inactive { color: #9ca3af; }
    </style>
</head>
<body>

<div class="iphone-mockup">
    <div class="dynamic-island"></div>
    <div class="status-bar">
        <span id="clock">11:08</span>
        <div class="flex space-x-2 items-center"><i class="fas fa-signal text-[10px]"></i><i class="fas fa-wifi text-[12px]"></i><i class="fas fa-battery-full text-[14px]"></i></div>
    </div>
    <div class="home-indicator"></div>

    <div class="app-content no-scrollbar" id="main-content">
        </div>

    <button id="chat-fab" onclick="openChat()" class="hidden absolute bottom-[100px] right-4 w-14 h-14 bg-[#7000ff] text-white rounded-full shadow-[0_5px_15px_rgba(112,0,255,0.4)] flex items-center justify-center text-2xl z-50 active:scale-90 transition pulse-badge">
        <i class="fas fa-comment-dots"></i>
        <span class="absolute top-0 right-0 w-4 h-4 bg-red-500 border-2 border-white rounded-full" id="chat-notif"></span>
    </button>

    <div id="chat-modal" class="absolute inset-0 bg-gray-50 z-[150] flex flex-col hidden translate-y-full chat-transition">
        <div class="pt-[50px] pb-3 px-4 bg-white border-b flex justify-between items-center shadow-sm relative">
            <div class="flex items-center">
                <div class="w-10 h-10 bg-green-100 rounded-full flex items-center justify-center text-green-600 mr-3">
                    <i class="fas fa-shopping-bag"></i>
                </div>
                <div>
                    <h3 class="font-bold text-[15px] leading-tight">Сборщик заказа</h3>
                    <p class="text-green-500 text-[11px] font-medium">В сети</p>
                </div>
            </div>
            <button onclick="closeChat()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center text-gray-600 active:scale-90 transition">
                <i class="fas fa-times"></i>
            </button>
            <div class="absolute bottom-[-1px] left-1/2 transform -translate-x-1/2 w-20 h-1.5 bg-gray-200 rounded-t-full"></div>
        </div>

        <div id="chat-messages" class="flex-1 p-4 overflow-y-auto space-y-4 no-scrollbar">
            <div class="flex items-end">
                <div class="bg-white p-2 rounded-2xl rounded-bl-none shadow-sm max-w-[85%] border border-gray-100">
                    <img src="image_0996bf.png" alt="Ваши продукты" class="rounded-xl w-full mb-2 bg-gray-100 object-cover max-h-[250px]">
                    <p class="text-[13px] text-gray-800 px-1">Здравствуйте! Ваш заказ полностью собран. На фото все ваши продукты. Вас все устраивает, нет поправок?</p>
                    <span class="text-[10px] text-gray-400 float-right mt-1">11:06</span>
                </div>
            </div>
        </div>

        <div id="chat-actions" class="p-4 bg-white border-t border-gray-100 flex flex-col space-y-3 pb-[35px] relative">
            <div id="timer-wrapper" class="flex justify-center fade-in">
                <div class="bg-red-100 text-red-600 px-3 py-1.5 rounded-full text-[12px] font-bold flex items-center shadow-sm border border-red-200 pulse-badge">
                    <i class="fas fa-clock mr-1.5 animate-pulse"></i> Ждем подтверждения: <span id="timer-display" class="ml-1 font-mono text-[13px]">05:00</span>
                </div>
            </div>
            <div class="flex space-x-2" id="reply-buttons">
                <button onclick="sendReply('Да, все верно, спасибо!')" class="bg-gray-100 hover:bg-gray-200 text-[#7000ff] font-bold text-[14px] px-4 py-3 rounded-2xl flex-1 text-center transition active:scale-95 shadow-sm border border-gray-200">
                    Да, все верно, спасибо!
                </button>
            </div>
             <div class="absolute bottom-[-10px] left-1/2 transform -translate-x-1/2 w-20 h-1.5 bg-gray-200 rounded-t-full"></div>
        </div>
    </div>

    <nav class="bottom-nav flex justify-between px-1 py-2">
        <button id="nav-rest" onclick="switchTab('rest')" class="nav-btn flex flex-col items-center tab-active active:scale-90 transition w-1/6">
            <i class="fas fa-utensils text-[22px] mb-1"></i>
            <span class="text-[9px] font-bold">Рестораны</span>
        </button>
        
        <button id="nav-shops" onclick="switchTab('shops')" class="nav-btn relative flex flex-col items-center tab-inactive active:scale-90 transition w-1/6">
            <div id="badge-new" class="absolute -top-3 left-1/2 transform -translate-x-1/2 bg-red-500 text-white text-[8px] font-black px-1.5 py-0.5 rounded-md z-10 pulse-badge border-2 border-white shadow-sm tracking-wider">
                НОВОЕ
            </div>
            <i class="fas fa-shopping-bag text-[22px] mb-1 relative z-0"></i>
            <span class="text-[9px] font-bold">Продукты</span>
        </button>
        
        <button class="nav-btn flex flex-col items-center tab-inactive active:scale-90 transition w-1/6" onclick="alert('Переход: Корзина')">
            <i class="fas fa-shopping-basket text-[22px] mb-1"></i>
            <span class="text-[9px] font-medium">Корзина</span>
        </button>
        
        <button class="nav-btn flex flex-col items-center tab-inactive active:scale-90 transition w-1/6" onclick="alert('Переход: Заказы')">
            <i class="fas fa-receipt text-[22px] mb-1"></i>
            <span class="text-[9px] font-medium">Заказы</span>
        </button>
        
        <button class="nav-btn flex flex-col items-center tab-inactive active:scale-90 transition w-1/6" onclick="alert('Открытие: Uzum Market')">
            <div class="w-[22px] h-[22px] bg-gray-300 text-white rounded-md flex items-center justify-center font-bold text-[10px] mb-1">U</div>
            <span class="text-[9px] font-medium">Маркет</span>
        </button>
        
        <button class="nav-btn flex flex-col items-center tab-inactive active:scale-90 transition w-1/6" onclick="alert('Переход: Профиль')">
            <i class="fas fa-user-circle text-[22px] mb-1"></i>
            <span class="text-[9px] font-medium">Профиль</span>
        </button>
    </nav>
</div>

<script>
    const viewRestaurants = `
        <div class="fade-in">
            <div class="flex justify-between items-start px-4 pt-4 bg-white">
                <div class="flex flex-col items-center cursor-pointer active:scale-95 transition" onclick="alert('Открытие: Uzum Market')">
                    <div class="w-16 h-16 bg-yellow-400 rounded-[20px] flex items-center justify-center text-[#7000ff] font-black text-2xl shadow-sm">U</div>
                    <span class="text-[11px] font-medium mt-1">Маркет</span>
                </div>
                <div class="flex flex-col items-center cursor-pointer active:scale-95 transition" onclick="alert('Акции')">
                    <div class="w-16 h-16 bg-orange-100 rounded-[20px] flex items-center justify-center text-orange-500 text-3xl shadow-sm"><i class="fas fa-percent"></i></div>
                    <span class="text-[11px] font-medium mt-1">Акции</span>
                </div>
                <div class="flex flex-col items-center cursor-pointer active:scale-95 transition" onclick="alert('Milliy Taom')">
                    <div class="w-16 h-16 bg-gray-50 rounded-[20px] flex items-center justify-center shadow-sm overflow-hidden p-1"><img src="https://images.unsplash.com/photo-1594998893017-36147cbcae05?auto=format&fit=crop&w=150" class="rounded-2xl object-cover w-full h-full"></div>
                    <span class="text-[11px] font-medium mt-1">Milliy</span>
                </div>
                <div class="flex flex-col items-center cursor-pointer active:scale-95 transition" onclick="alert('Премиум Рестораны')">
                    <div class="w-16 h-16 bg-gray-50 rounded-[20px] flex items-center justify-center shadow-sm overflow-hidden p-1">
                        <img src="https://images.unsplash.com/photo-1574484284002-952d92456975?auto=format&fit=crop&w=150" class="rounded-2xl object-cover w-full h-full">
                    </div>
                    <span class="text-[11px] font-medium mt-1">Премиум</span>
                </div>
                <div class="flex flex-col items-center cursor-pointer active:scale-95 transition" onclick="alert('Десерты')">
                    <div class="w-16 h-16 bg-pink-100 rounded-[20px] flex items-center justify-center text-pink-500 text-3xl shadow-sm"><i class="fas fa-ice-cream"></i></div>
                    <span class="text-[11px] font-medium mt-1">Десерты</span>
                </div>
            </div>

            <div class="flex overflow-x-auto space-x-3 px-4 pb-2 mt-4 no-scrollbar snap-x snap-mandatory scroll-smooth">
                <div class="snap-start w-[280px] h-[160px] flex-shrink-0 bg-blue-600 rounded-[24px] overflow-hidden relative shadow-sm cursor-pointer active:scale-95 transition">
                    <img src="https://images.unsplash.com/photo-1622483767028-3f66f32aef97?auto=format&fit=crop&w=400" class="w-full h-full object-cover opacity-80">
                    <h3 class="absolute bottom-4 left-4 text-white font-black text-2xl leading-tight">C PEPSI<br>ВКУСНЕЕ</h3>
                </div>
                <div class="snap-start w-[240px] h-[160px] flex-shrink-0 bg-gray-900 rounded-[24px] overflow-hidden relative shadow-sm cursor-pointer active:scale-95 transition">
                    <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=400" class="w-full h-full object-cover opacity-60">
                    <div class="absolute top-4 left-4 bg-pink-500 text-white text-[10px] font-bold px-2 py-0.5 rounded-md">В ПОДАРОК</div>
                    <h3 class="absolute top-10 left-4 text-white font-bold text-xl">Бургер</h3>
                </div>
                <div class="snap-start w-2 h-10 flex-shrink-0"></div> 
            </div>

            <div class="flex overflow-x-auto space-x-4 px-4 py-4 no-scrollbar snap-x snap-mandatory scroll-smooth">
                <div class="snap-start flex flex-col items-center flex-shrink-0"><div class="w-[80px] h-[80px] bg-white rounded-full shadow-sm flex items-center justify-center p-1"><img src="https://images.unsplash.com/photo-1626700051175-6818013e1d4f?auto=format&fit=crop&w=150" class="w-full h-full rounded-full object-cover"></div><span class="text-[12px] font-medium mt-2">Лаваш</span></div>
                <div class="snap-start flex flex-col items-center flex-shrink-0"><div class="w-[80px] h-[80px] bg-white rounded-full shadow-sm flex items-center justify-center p-1"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=150" class="w-full h-full rounded-full object-cover"></div><span class="text-[12px] font-medium mt-2">Бургеры</span></div>
                <div class="snap-start flex flex-col items-center flex-shrink-0"><div class="w-[80px] h-[80px] bg-white rounded-full shadow-sm flex items-center justify-center p-1"><img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=150" class="w-full h-full rounded-full object-cover"></div><span class="text-[12px] font-medium mt-2">Пицца</span></div>
                <div class="snap-start flex flex-col items-center flex-shrink-0"><div class="w-[80px] h-[80px] bg-white rounded-full shadow-sm flex items-center justify-center p-1"><img src="https://images.unsplash.com/photo-1579871494447-9811cf80d66c?auto=format&fit=crop&w=150" class="w-full h-full rounded-full object-cover"></div><span class="text-[12px] font-medium mt-2">Суши</span></div>
            </div>

            <div class="px-4 pb-6 mt-2">
                <h2 class="text-2xl font-black mb-4">Рестораны</h2>
                <div class="bg-white rounded-[24px] overflow-hidden shadow-[0_4px_20px_rgba(0,0,0,0.05)] border border-gray-100">
                    <div class="h-40 bg-gray-200 relative">
                        <img src="https://images.unsplash.com/photo-1561758033-d89a9ad46330?auto=format&fit=crop&w=800" class="w-full h-full object-cover">
                        <div class="absolute top-4 left-4 bg-white px-3 py-1 rounded-full text-xs font-bold shadow-sm">20-30 мин</div>
                    </div>
                    <div class="p-4 flex justify-between items-start">
                        <div>
                            <h4 class="font-bold text-xl uppercase">EVOS</h4>
                            <p class="text-[13px] text-gray-500 mt-0.5">Бургеры • Лаваш • Фаст-фуд</p>
                        </div>
                        <div class="bg-gray-100 px-2 py-1 rounded-lg flex items-center space-x-1">
                            <i class="fas fa-star text-yellow-500 text-xs"></i><span class="text-sm font-bold">4.8</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    `;

    const viewShops = `
        <div class="fade-in">
            <div class="grid grid-cols-4 gap-y-4 gap-x-2 p-4 pt-4 bg-white">
                <div class="flex flex-col items-center"><div class="w-16 h-16 bg-green-50 rounded-[20px] flex items-center justify-center text-green-600 text-3xl shadow-sm"><i class="fas fa-shopping-cart"></i></div><span class="text-[11px] font-medium mt-1">Супермаркет</span></div>
                <div class="flex flex-col items-center"><div class="w-16 h-16 bg-red-100 rounded-[20px] flex items-center justify-center text-red-500 text-3xl shadow-sm"><i class="fas fa-medkit"></i></div><span class="text-[11px] font-medium mt-1">Аптеки</span></div>
                <div class="flex flex-col items-center"><div class="w-16 h-16 bg-pink-100 rounded-[20px] flex items-center justify-center text-pink-500 text-3xl shadow-sm"><i class="fas fa-spa"></i></div><span class="text-[11px] font-medium mt-1">Косметика</span></div>
                <div class="flex flex-col items-center"><div class="w-16 h-16 bg-blue-100 rounded-[20px] flex items-center justify-center text-blue-500 text-3xl shadow-sm"><i class="fas fa-paw"></i></div><span class="text-[11px] font-medium mt-1">Зоотовары</span></div>
            </div>

            <div class="flex overflow-x-auto space-x-3 px-4 pb-2 mt-2 no-scrollbar snap-x snap-mandatory scroll-smooth">
                <div class="snap-start w-[280px] h-[160px] flex-shrink-0 bg-gradient-to-r from-green-400 to-green-600 rounded-[24px] overflow-hidden relative shadow-sm">
                    <img src="https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=400" class="absolute right-0 h-full w-1/2 object-cover opacity-90 rounded-l-[40px]">
                    <div class="absolute inset-0 bg-gradient-to-r from-green-600 via-green-500 to-transparent w-2/3"></div>
                    <div class="relative z-10 p-5 flex flex-col h-full justify-center">
                        <h3 class="text-white font-black text-2xl leading-tight">Продукты<br>за 15 мин</h3>
                        <div class="bg-white text-green-600 font-bold text-xs inline-block px-3 py-1.5 rounded-full mt-3 w-max shadow-sm">Скидка -30%</div>
                    </div>
                </div>
                <div class="snap-start w-2 h-10 flex-shrink-0"></div>
            </div>

            <div class="px-4 pb-6 mt-2">
                <h2 class="text-2xl font-black mb-4">Все магазины</h2>
                <div class="bg-white rounded-[24px] overflow-hidden shadow-[0_4px_20px_rgba(0,0,0,0.05)] border border-gray-100">
                    <div class="h-40 bg-gray-200 relative">
                        <img src="https://images.unsplash.com/photo-1604719312566-8912e9227c6a?auto=format&fit=crop&w=800" class="w-full h-full object-cover">
                        <div class="absolute top-4 left-4 bg-white px-3 py-1 rounded-full text-xs font-bold shadow-sm flex items-center"><i class="fas fa-bolt text-yellow-500 mr-1"></i> До 45 мин</div>
                    </div>
                    <div class="p-4 flex justify-between items-start">
                        <div>
                            <h4 class="font-bold text-xl">Korzinka</h4>
                            <p class="text-[13px] text-gray-500 mt-0.5">Супермаркет • Свежие продукты</p>
                        </div>
                        <div class="bg-gray-100 px-2 py-1 rounded-lg flex items-center space-x-1">
                            <i class="fas fa-star text-yellow-500 text-xs"></i><span class="text-sm font-bold">4.7</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    `;

    
    let chatTimerInterval;
    let timeRemaining = 300; // 5 минут
    let isTimerRunning = false;

    function openChat() {
        const modal = document.getElementById('chat-modal');
        modal.classList.remove('hidden');
        setTimeout(() => {
            modal.classList.remove('translate-y-full');
        }, 10);

        if (!isTimerRunning) {
            startTimer();
            isTimerRunning = true;
        }
    }

    function closeChat() {
        const modal = document.getElementById('chat-modal');
        modal.classList.add('translate-y-full');
        setTimeout(() => {
            modal.classList.add('hidden');
        }, 300); 
    }

    function startTimer() {
        chatTimerInterval = setInterval(() => {
            timeRemaining--;
            if (timeRemaining <= 0) {
                clearInterval(chatTimerInterval);
                document.getElementById('timer-display').innerText = "00:00";
            } else {
                let m = Math.floor(timeRemaining / 60);
                let s = timeRemaining % 60;
                document.getElementById('timer-display').innerText = 
                    (m < 10 ? "0" + m : m) + ":" + (s < 10 ? "0" + s : s);
            }
        }, 1000);
    }

    function sendReply(msg) {
        // Останавливаем таймер и прячем его
        clearInterval(chatTimerInterval);
        document.getElementById('timer-wrapper').style.display = 'none';

        // Добавляем сообщение пользователя
        const chatContainer = document.getElementById('chat-messages');
        chatContainer.innerHTML += `
            <div class="flex items-end justify-end mt-4 fade-in">
                <div class="bg-[#7000ff] text-white p-3 rounded-2xl rounded-br-none shadow-sm text-[13px] max-w-[80%]">
                    ${msg}
                </div>
            </div>
        `;
        chatContainer.scrollTop = chatContainer.scrollHeight;

        // Меняем кнопки на статус
        document.getElementById('reply-buttons').innerHTML = `
            <div class="w-full bg-gray-50 text-gray-400 py-3 rounded-2xl text-sm text-center border border-gray-100 font-medium">
                Ожидание ответа...
            </div>
        `;

        // Ответ курьера через 1.5 секунды
        setTimeout(() => {
            document.getElementById('reply-buttons').innerHTML = `
                <div class="w-full bg-gray-50 text-gray-400 py-3 rounded-2xl text-sm text-center border border-gray-100 font-medium">
                    Сборка завершена
                </div>
            `;
            chatContainer.innerHTML += `
                <div class="flex items-end mt-4 fade-in">
                    <div class="bg-white p-3 rounded-2xl rounded-bl-none shadow-sm text-[13px] text-gray-800 border border-gray-100">
                        Отлично! Передаю курьеру, скоро будем у вас 🚀
                    </div>
                </div>
            `;
            chatContainer.scrollTop = chatContainer.scrollHeight;
            
            // Убираем красную точку с иконки чата
            const notif = document.getElementById('chat-notif');
            if (notif) notif.classList.add('hidden');
        }, 1500);
    }

    // === ПЕРЕКЛЮЧЕНИЕ ВКЛАДОК ===
    function switchTab(tabId) {
        const contentDiv = document.getElementById('main-content');
        const btnRest = document.getElementById('nav-rest');
        const btnShops = document.getElementById('nav-shops');
        const chatFab = document.getElementById('chat-fab');

        // Сброс всех кнопок в серый
        document.querySelectorAll('.nav-btn').forEach(btn => {
            btn.classList.remove('tab-active');
            btn.classList.add('tab-inactive');
            btn.querySelector('span').classList.remove('font-bold');
            btn.querySelector('span').classList.add('font-medium');
        });

        // Логика переключения
        if (tabId === 'rest') {
            btnRest.classList.remove('tab-inactive');
            btnRest.classList.add('tab-active');
            btnRest.querySelector('span').classList.add('font-bold');
            contentDiv.innerHTML = viewRestaurants;
            chatFab.classList.add('hidden'); // Прячем чат в ресторанах
        } else if (tabId === 'shops') {
            btnShops.classList.remove('tab-inactive');
            btnShops.classList.add('tab-active');
            btnShops.querySelector('span').classList.add('font-bold');
            contentDiv.innerHTML = viewShops;
            chatFab.classList.remove('hidden'); // Показываем чат в продуктах
        }
    }

    // Обновление часов в статус-баре
    setInterval(() => {
        const now = new Date();
        document.getElementById('clock').innerText = now.getHours() + ':' + (now.getMinutes() < 10 ? '0' : '') + now.getMinutes();
    }, 1000);

    // Старт
    window.onload = () => switchTab('rest');
</script>
</body>
</html>
