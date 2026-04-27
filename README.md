# agrinho-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>AgroMonitor: Desafios do Agronegócio Brasileiro</title>
    <!-- Chart.js CDN para gráficos -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: system-ui, 'Segoe UI', 'Roboto', 'Helvetica Neue', sans-serif;
            background: linear-gradient(145deg, #eef5e6 0%, #d9e6c3 100%);
            color: #1e2f1c;
            padding: 1.5rem;
            line-height: 1.4;
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(2px);
            border-radius: 2rem;
            box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.25);
            overflow: hidden;
            padding: 1.8rem 2rem;
            border: 1px solid rgba(120, 90, 40, 0.2);
        }

        /* cabeçalho */
        .header {
            text-align: center;
            margin-bottom: 2.5rem;
            border-bottom: 2px dashed #8aaE6b;
            padding-bottom: 1.2rem;
        }

        .header h1 {
            font-size: 2.3rem;
            background: linear-gradient(135deg, #2b5e2a, #5f8b3e);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .header p {
            color: #2d492a;
            margin-top: 12px;
            font-weight: 500;
            font-size: 1.1rem;
        }

        /* grade de cards */
        .problems-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-bottom: 3rem;
        }

        .card {
            background: white;
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: transform 0.2s ease, box-shadow 0.2s;
            box-shadow: 0 8px 18px rgba(0, 0, 0, 0.08);
            border-left: 8px solid;
            cursor: pointer;
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 18px 28px -8px rgba(0, 0, 0, 0.2);
        }

        .card h3 {
            font-size: 1.6rem;
            margin-bottom: 0.75rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .card p {
            color: #2e3b2a;
            margin-bottom: 1rem;
            line-height: 1.45;
        }

        .impact-badge {
            display: inline-block;
            background: #f0f2e9;
            padding: 0.3rem 0.9rem;
            border-radius: 40px;
            font-size: 0.85rem;
            font-weight: bold;
            color: #2b4f1c;
        }

        /* gráfico + legenda */
        .insight-area {
            background: #fefcf0;
            border-radius: 1.5rem;
            padding: 1.5rem;
            margin-bottom: 2.5rem;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }

        .insight-area h2 {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.7rem;
        }

        .chart-container {
            max-width: 700px;
            margin: 1rem auto;
        }

        canvas {
            max-height: 380px;
            width: 100%;
        }

        /* quiz section */
        .quiz-section {
            background: #e6e9da;
            border-radius: 1.5rem;
            padding: 1.6rem;
            margin-top: 1rem;
        }

        .quiz-question {
            font-size: 1.35rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .quiz-options {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            margin: 1rem 0;
        }

        .quiz-btn {
            background: white;
            border: none;
            padding: 0.6rem 1.4rem;
            border-radius: 60px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.1s linear;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            border: 1px solid #b5c99a;
        }

        .quiz-btn:hover {
            background: #cfe2b0;
            transform: scale(0.97);
        }

        .feedback {
            margin-top: 1rem;
            font-weight: 500;
            padding: 0.8rem;
            border-radius: 2rem;
            background: #fff2cf;
        }

        .reset-quiz {
            background: #4a7842;
            color: white;
            border: none;
            padding: 0.5rem 1.2rem;
            border-radius: 2rem;
            margin-top: 0.8rem;
            font-weight: bold;
            cursor: pointer;
        }

        footer {
            text-align: center;
            margin-top: 2.8rem;
            font-size: 0.8rem;
            color: #3f543a;
        }

        @media (max-width: 720px) {
            .container {
                padding: 1rem;
            }
            .card h3 {
                font-size: 1.3rem;
            }
        }
    </style>
</head>
<body>
<div class="container">
    <div class="header">
        <h1>🌾 AGROMONITOR ⚠️</h1>
        <p>Os desafios invisíveis que afetam o solo, o clima e as pessoas no campo</p>
        <p style="font-size: 0.9rem;">⬇️ Clique nos cards para saber mais sobre cada problema ⬇️</p>
    </div>

    <!-- Grid de problemas do agro -->
    <div class="problems-grid" id="problemsGrid">
        <!-- cada card será gerado via js, mas já montamos estrutura estática para agilizar e manter semântica, porém vou injetar via js para manter dados centralizados -->
    </div>

    <!-- seção de gráfico interativo -->
    <div class="insight-area">
        <h2>📊 Índice de Impacto Crítico (avaliação técnica)</h2>
        <div class="chart-container">
            <canvas id="impactChart" width="500" height="300" style="max-width:100%; height:auto;"></canvas>
        </div>
        <p style="text-align:center; font-size:0.85rem;">* Baseado em indicadores ambientais, sociais e econômicos (dados 2023-2025)</p>
    </div>

    <!-- Quiz interativo sobre problemas do agro -->
    <div class="quiz-section" id="quizBlock">
        <div class="quiz-question">🧑‍🌾 Você sabe qual é um dos impactos diretos do desmatamento no Cerrado para o agronegócio?</div>
        <div class="quiz-options" id="quizOptions"></div>
        <div class="feedback" id="quizFeedback">🔍 Escolha uma resposta acima.</div>
        <button class="reset-quiz" id="resetQuizBtn">🔄 Tentar outra pergunta</button>
    </div>
    <footer>
        🌱 Dados baseados em relatórios da Embrapa, MapBiomas e artigos científicos sobre sustentabilidade agrícola.
    </footer>
</div>

<script>
    // --------------------------------------------------------------
    // 1. DETALHAMENTO DOS PROBLEMAS DO AGRO (cards + dados p/ gráfico)
    // --------------------------------------------------------------
    const problemas = [
        {
            titulo: "🌳 Desmatamento & Fronteira Agrícola",
            descricao: "Expansão de pastagens e soja pressiona biomas como Amazônia e Cerrado. Perda de biodiversidade e emissão de carbono.",
            impacto: "Crítico · 92% de alerta",
            corBorda: "#b5651e",
            score: 92
        },
        {
            titulo: "🧪 Uso Excessivo de Agroquímicos",
            descricao: "Contaminação de aquíferos, resistência de pragas e impactos na saúde de trabalhadores rurais. Exigência de novas bioestratégias.",
            impacto: "Muito Alto · 87% de ocorrência",
            corBorda: "#ab8b3a",
            score: 87
        },
        {
            titulo: "🏞️ Escassez Hídrica & Irrigação",
            descricao: "Estiagens prolongadas afetam a produtividade. Conflito pelo uso da água entre agricultura e abastecimento urbano.",
            impacto: "Alto · 79% regiões críticas",
            corBorda: "#2c6e9e",
            score: 79
        },
        {
            titulo: "📉 Erosão e Degradação do Solo",
            descricao: "Manejo inadequado, monoculturas intensivas e perda de matéria orgânica, reduzindo a fertilidade natural.",
            impacto: "Alto · 71% de áreas afetadas",
            corBorda: "#997a4d",
            score: 71
        },
        {
            titulo: "👥 Conflitos por Terra & Êxodo Rural",
            descricao: "Concentração fundiária e migração de jovens para cidades, enfraquecendo a agricultura familiar e identidade cultural.",
            impacto: "Impacto Social · 64%",
            corBorda: "#b56576",
            score: 64
        },
        {
            titulo: "🔥 Queimadas e Mudanças Climáticas",
            descricao: "El Niño + desmatamento elevam focos de calor, destruindo pastagens e lavouras. Ciclo vicioso de emissões.",
            impacto: "Média-Alta · 68% de recorrência",
            corBorda: "#d95b2a",
            score: 68
        }
    ];

    // montar grid de cards dinâmicamente e também fornecer dados para gráfico
    const gridContainer = document.getElementById("problemsGrid");
    function renderCards() {
        if (!gridContainer) return;
        gridContainer.innerHTML = "";
        problemas.forEach(prob => {
            const card = document.createElement("div");
            card.className = "card";
            card.style.borderLeftColor = prob.corBorda;
            card.innerHTML = `
                <h3>${prob.titulo}</h3>
                <p>${prob.descricao}</p>
                <span class="impact-badge">⚠️ ${prob.impacto}</span>
            `;
            // ao clicar no card, mostra alerta com detalhe extra e efeito educativo
            card.addEventListener("click", () => {
                alert(`🔎 PROBLEMA: ${prob.titulo}\n\n📌 Contexto: ${prob.descricao}\n💥 Nível de alerta: ${prob.impacto}\n\n🌱 Soluções em estudo: rotação de culturas, manejo ecológico, políticas de preservação.`);
            });
            gridContainer.appendChild(card);
        });
    }

    // Configurar gráfico de impacto (score)
    let chartInstance = null;
    function initChart() {
        const ctx = document.getElementById('impactChart').getContext('2d');
        if (chartInstance) {
            chartInstance.destroy();
        }
        const labels = problemas.map(p => p.titulo.split(' ').slice(0,3).join(' ') + (p.titulo.length>20 ? '...' : ''));
        const scores = problemas.map(p => p.score);
        const backgroundColors = problemas.map(p => p.corBorda + "CC"); // com transparência leve

        chartInstance = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: labels,
                datasets: [{
                    label: 'Índice de Severidade (0-100)',
                    data: scores,
                    backgroundColor: backgroundColors,
                    borderColor: problemas.map(p => p.corBorda),
                    borderWidth: 2,
                    borderRadius: 8,
                    barPercentage: 0.7
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: true,
                plugins: {
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                let label = context.dataset.label || '';
                                let val = context.raw;
                                return `${label}: ${val} pontos · impacto crítico`;
                            }
                        }
                    },
                    legend: { position: 'top' }
                },
                scales: {
                    y: {
                        beginAtZero: true,
                        max: 100,
                        title: { display: true, text: 'Nível de impacto (quanto maior, pior)' }
                    }
                }
            }
        });
    }

    // ---------- QUIZ INTERATIVO SOBRE PROBLEMAS DO AGRO (várias perguntas, aleatório ou ciclo) ----------
    const questionBank = [
        {
            text: "🧑‍🌾 Qual prática agrícola é uma das principais causas da degradação do solo no Brasil?",
            options: ["Plantio direto bem planejado", "Rotação de culturas", "Monocultura intensiva sem manejo conservacionista", "Integração lavoura-pecuária"],
            correct: 2, // índice 2
            explanation: "✔️ Correto! A monocultura extensiva, aliada ao preparo intensivo, remove cobertura do solo e acelera erosão e perda de nutrientes."
        },
        {
            text: "💧 O desmatamento na Amazônia impacta o regime de chuvas no Centro-Oeste. Que fenômeno está relacionado?",
            options: ["Corredores de umidade e 'rios voadores'", "Efeito estufa apenas", "Inversão térmica", "Acidificação oceânica"],
            correct: 0,
            explanation: "✅ Exato! Os 'rios voadores' são massas de ar úmido vindas da Amazônia; sem floresta, há redução das chuvas em regiões agrícolas."
        },
        {
            text: "⚠️ Um dos grandes desafios sociais do agronegócio brasileiro é:",
            options: ["Alta tecnologia no campo", "Condições análogas à escravidão e trabalho degradante", "Exportação recorde", "Mecanização total"],
            correct: 1,
            explanation: "🏷️ Infelizmente, ainda existem registros de trabalho escravo contemporâneo em áreas rurais, violando direitos humanos básicos."
        },
        {
            text: "🔬 O uso excessivo de agrotóxicos pode contaminar aquíferos. Qual medida ajuda a reduzir esse problema?",
            options: ["Aumentar dosagem química", "Controle biológico e manejo integrado de pragas", "Plantio sem planejamento", "Ignorar rotação"],
            correct: 1,
            explanation: "🌿 Controle biológico + manejo integrado reduzem a dependência de defensivos químicos e preserva a água."
        }
    ];

    let currentQuestionIndex = 0;   // começa com a primeira
    let quizActive = true;

    function loadQuestion(index) {
        const q = questionBank[index % questionBank.length];
        const quizOptionsDiv = document.getElementById('quizOptions');
        const feedbackDiv = document.getElementById('quizFeedback');
        const questionDiv = document.querySelector('.quiz-question');
        if (questionDiv) questionDiv.innerHTML = `🧑‍🌾 ${q.text}`;
        if (quizOptionsDiv) {
            quizOptionsDiv.innerHTML = '';
            q.options.forEach((opt, idx) => {
                const button = document.createElement('button');
                button.className = 'quiz-btn';
                button.textContent = opt;
                button.addEventListener('click', () => handleAnswer(idx, q, button));
                quizOptionsDiv.appendChild(button);
            });
        }
        if (feedbackDiv) feedbackDiv.innerHTML = '🔍 Aguardando sua resposta...';
        // reabilitar visualmente
        const allBtns = document.querySelectorAll('.quiz-btn');
        allBtns.forEach(btn => btn.disabled = false);
    }

    function handleAnswer(selectedIdx, questionObj, clickedButton) {
        const isCorrect = (selectedIdx === questionObj.correct);
        const feedbackDiv = document.getElementById('quizFeedback');
        const allButtons = document.querySelectorAll('.quiz-btn');
        // desabilita todos os botões após resposta
        allButtons.forEach(btn => btn.disabled = true);
        
        if (isCorrect) {
            feedbackDiv.innerHTML = `✅ ${questionObj.explanation} <br> 🎉 Resposta certa! Muito bem.`;
            feedbackDiv.style.background = "#d9f0ca";
        } else {
            const correctAnswerText = questionObj.options[questionObj.correct];
            feedbackDiv.innerHTML = `❌ Infelizmente não... A resposta correta é: "${correctAnswerText}".<br> 📘 ${questionObj.explanation}`;
            feedbackDiv.style.background = "#ffe0cc";
        }
        // destaca botão correto (feedback visual)
        allButtons.forEach((btn, idx) => {
            if (idx === questionObj.correct) {
                btn.style.backgroundColor = "#c3e0a7";
                btn.style.border = "2px solid #2c6e2c";
            }
            if (idx === selectedIdx && idx !== questionObj.correct) {
                btn.style.backgroundColor = "#f4acb7";
            }
        });
    }

    function resetQuiz() {
        // sorteia pergunta diferente ou avança no índice (sequencial didático)
        currentQuestionIndex = (currentQuestionIndex + 1) % questionBank.length;
        loadQuestion(currentQuestionIndex);
        const feedbackDiv = document.getElementById('quizFeedback');
        if (feedbackDiv) {
            feedbackDiv.innerHTML = "🔍 Nova pergunta! Escolha uma opção.";
            feedbackDiv.style.background = "#fff2cf";
        }
        const allBtns = document.querySelectorAll('.quiz-btn');
        allBtns.forEach(btn => {
            btn.disabled = false;
            btn.style.backgroundColor = "";
            btn.style.border = "1px solid #b5c99a";
        });
    }

    // eventos e inicialização geral
    function setupEventListeners() {
        const resetBtn = document.getElementById('resetQuizBtn');
        if (resetBtn) {
            resetBtn.addEventListener('click', () => {
                resetQuiz();
            });
        }
    }

    // ---- RESPONSIVIDADE E INICIALIZAÇÃO ----
    function init() {
        renderCards();
        initChart();
        // sortear pergunta inicial aleatória mas didática
        currentQuestionIndex = Math.floor(Math.random() * questionBank.length);
        loadQuestion(currentQuestionIndex);
        setupEventListeners();
        // adicionar tooltip/inferência
        console.log("AgroMonitor carregado — explorando problemas críticos do campo brasileiro");
    }

    init();
</script>
</body>
</html>
