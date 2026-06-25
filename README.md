<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akıllı Not Düzenleyici</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
</head>
<body class="bg-gray-900 text-gray-100 min-h-screen flex flex-col items-center p-6">

    <main class="w-full max-w-4xl bg-gray-800 p-6 rounded-2xl shadow-xl mt-10">
        <h1 class="text-3xl font-bold text-center text-indigo-400 mb-2">📝 Akıllı Not Düzenleyici</h1>
        <p class="text-gray-400 text-center mb-6">Dağınık notlarınızı yapay zeka ile saniyeler içinde düzenleyin, özetleyin ve test kartları oluşturun.</p>

        <div class="mb-4">
            <label class="block text-sm font-medium text-gray-300 mb-1">Gemini API Key Giriniz:</label>
            <input type="password" id="apiKey" class="w-full p-3 bg-gray-700 rounded-lg border border-gray-600 text-white focus:outline-none focus:border-indigo-500" placeholder="AIZA... ile başlayan anahtarınızı girin">
            <p class="text-xs text-gray-500 mt-1">Not: API key güvenle sadece tarayıcınızda kullanılır, hiçbir yere kaydedilmez.</p>
        </div>

        <div class="mb-6">
            <label class="block text-sm font-medium text-gray-300 mb-1">Dağınık/Uzun Ders Notunuz:</label>
            <textarea id="noteInput" rows="6" class="w-full p-3 bg-gray-700 rounded-lg border border-gray-600 text-white focus:outline-none focus:border-indigo-500" placeholder="Buraya ders notunuzu yapıştırın veya yazın..."></textarea>
        </div>

        <button id="processBtn" onclick="generateSmartNote()" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 px-6 rounded-lg transition duration-200 shadow-md">
            🪄 Notu Akıllandır ve Düzenle
        </button>

        <div id="loading" class="hidden text-center my-6 text-indigo-400 animate-pulse font-medium">
            🤖 Yapay zeka notunuzu analiz ediyor, lütfen bekleyin...
        </div>

        <div id="outputContainer" class="hidden mt-8 space-y-6 border-t border-gray-700 pt-6">
            <div>
                <h3 class="text-xl font-semibold text-emerald-400 mb-2">✨ Yapılandırılmış Özet</h3>
                <div id="summaryOutput" class="bg-gray-700 p-4 rounded-lg text-gray-200 whitespace-pre-line"></div>
            </div>

            <div>
                <h3 class="text-xl font-semibold text-amber-400 mb-2">🔑 Anahtar Kelimeler</h3>
                <div id="keywordsOutput" class="flex flex-wrap gap-2"></div>
            </div>

            <div>
                <h3 class="text-xl font-semibold text-purple-400 mb-2">🃏 Çalışma Kartları (Flashcards)</h3>
                <div id="flashcardsOutput" class="space-y-3"></div>
            </div>
        </div>
    </main>

    <script>
        async function generateSmartNote() {
            const apiKey = document.getElementById('apiKey').value.trim();
            const noteInput = document.getElementById('noteInput').value.trim();
            
            if (!apiKey || !noteInput) {
                alert('Lütfen hem API anahtarını hem de ders notunu doldurun!');
                return;
            }

            // Arayüz durumlarını ayarla
            document.getElementById('loading').classList.remove('hidden');
            document.getElementById('outputContainer').classList.add('hidden');
            document.getElementById('processBtn').disabled = true;

            // Yapay zekaya gönderilecek talimat (System Prompt)
            const systemPrompt = `Sen uzman bir eğitim tasarımcısısın. Sana verilen karmaşık veya dağınık ders notunu analiz et. 
            Lütfen yanıtını kesinlikle ve sadece aşağıdaki JSON formatında ver, başka hiçbir açıklama metni ekleme:
            {
                "summary": "Notun akademik ve düzenli bir özeti...",
                "keywords": ["kelime1", "kelime2", "kelime3"],
                "flashcards": [
                    {"question": "Soru 1", "answer": "Cevap 1"},
                    {"question": "Soru 2", "answer": "Cevap 2"}
                ]
            }
            Analiz edilecek not: ${noteInput}`;

            try {
                // Gemini API İsteyi (v1beta sürümü ücretsiz kotaya uygundur)
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: systemPrompt }] }]
                    })
                });

                const data = await response.json();
                let aiTextResponse = data.candidates[0].content.parts[0].text;
                
                // Markdown kod bloklarını temizleme (JSON'u saf hale getirmek için)
                aiTextResponse = aiTextResponse.replace(/```json/g, '').replace(/```/g, '').trim();
                
                const result = JSON.parse(aiTextResponse);

                // Sonuçları Ekrana Yazdır
                document.getElementById('summaryOutput').innerText = result.summary;
                
                // Anahtar kelimeleri bas
                const keywordsDiv = document.getElementById('keywordsOutput');
                keywordsDiv.innerHTML = '';
                result.keywords.forEach(word => {
                    keywordsDiv.innerHTML += `<span class="bg-gray-700 text-amber-300 px-3 py-1 rounded-full text-sm border border-amber-500/30">#${word}</span>`;
                });

                // Flashcardları bas
                const flashcardsDiv = document.getElementById('flashcardsOutput');
                flashcardsDiv.innerHTML = '';
                result.flashcards.forEach(card => {
                    flashcardsDiv.innerHTML += `
                        <div class="bg-gray-700/50 p-3 rounded-lg border-l-4 border-purple-500">
                            <p class="font-semibold text-purple-300">❓ Soru: ${card.question}</p>
                            <p class="text-gray-300 mt-1">💡 Cevap: ${card.answer}</p>
                        </div>`;
                });

                // Sonuç alanını göster
                document.getElementById('outputContainer').classList.remove('hidden');

            } catch (error) {
                console.error(error);
                alert('Yapay zeka yanıtı işlenirken bir hata oluştu. Lütfen API anahtarınızı veya internetinizi kontrol edin.');
            } finally {
                document.getElementById('loading').classList.add('hidden');
                document.getElementById('processBtn').disabled = false;
            }
        }
    </script>
</body>
</html>
