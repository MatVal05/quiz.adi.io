<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Immunologia Pro Quiz - LEGO Edition</title>
    <style>
        :root {
            --lego-red: #d00000;
            --lego-blue: #0055ad;
            --lego-yellow: #ffcf00;
            --lego-green: #237841;
            --bg-color: #e5e5e5;
            --dark-grey: #333;
        }

        body {
            font-family: 'Arial Black', Gadget, sans-serif;
            background-color: var(--bg-color);
            background-image: radial-gradient(circle, #bbb 15%, transparent 15%), radial-gradient(circle, #bbb 15%, transparent 15%);
            background-size: 40px 40px;
            background-position: 0 0, 20px 20px;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        #quiz-container {
            background: white;
            width: 100%;
            max-width: 800px;
            padding: 25px;
            border: 6px solid var(--dark-grey);
            border-radius: 10px;
            box-shadow: 15px 15px 0px var(--lego-red);
            position: relative;
        }

        h1 {
            background: var(--lego-yellow);
            color: var(--dark-grey);
            text-align: center;
            padding: 15px;
            margin: -25px -25px 20px -25px;
            border-bottom: 6px solid var(--dark-grey);
            border-radius: 4px 4px 0 0;
            text-transform: uppercase;
        }

        .progress-container {
            height: 20px;
            background: #eee;
            border: 3px solid var(--dark-grey);
            margin-bottom: 20px;
        }

        #progress-bar {
            height: 100%;
            width: 0%;
            background: var(--lego-green);
            transition: width 0.3s;
        }

        .question-card { display: none; }
        .question-card.active { display: block; }

        .question-text {
            font-size: 1.2em;
            margin-bottom: 20px;
            color: var(--dark-grey);
            line-height: 1.4;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option {
            padding: 15px;
            background: #f0f0f0;
            border: 3px solid #ccc;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.2s;
            font-family: 'Segoe UI', sans-serif;
            font-weight: bold;
        }

        .option:hover { border-color: var(--lego-blue); background: #eef; }
        .option.selected { border-color: var(--lego-yellow); background: #fffde7; }
        .option.correct { background: var(--lego-green) !important; color: white; border-color: #1a5a31; }
        .option.wrong { background: var(--lego-red) !important; color: white; border-color: #8b0000; }

        .controls {
            margin-top: 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        button {
            padding: 12px 25px;
            font-weight: bold;
            border: 3px solid var(--dark-grey);
            cursor: pointer;
            box-shadow: 4px 4px 0px var(--dark-grey);
            text-transform: uppercase;
        }

        button:active { transform: translate(2px, 2px); box-shadow: 2px 2px 0px var(--dark-grey); }
        
        #check-btn { background: var(--lego-blue); color: white; }
        #next-btn { background: var(--lego-yellow); display: none; }
        #restart-btn { background: var(--lego-red); color: white; display: none; }

        #score-board {
            text-align: center;
            font-size: 1.5em;
            display: none;
        }

        .feedback-text {
            margin-top: 15px;
            font-style: italic;
            font-weight: bold;
            min-height: 20px;
        }
    </style>
</head>
<body>

<div id="quiz-container">
    <h1>Immunologia Master Quiz</h1>
    <div class="progress-container"><div id="progress-bar"></div></div>
    
    <div id="quiz-content">
        <!-- Le domande verranno inserite qui dal JS -->
    </div>

    <div id="feedback" class="feedback-text"></div>

    <div id="score-board">
        <h2>Quiz Completato!</h2>
        <p id="final-score"></p>
    </div>

    <div class="controls">
        <span id="q-counter">Domanda 1 / 29</span>
        <button id="check-btn">Verifica Risposta</button>
        <button id="next-btn">Prossima</button>
        <button id="restart-btn">Riprova il Quiz</button>
    </div>
</div>

<script>
    const quizData = [
        {
            q: "Perché i neonati con Agammaglobulinemia legata all'X (XLA) sono asintomatici per i primi 10 mesi?",
            options: [
                "Perché il loro midollo produce una quota basale di IgM fino allo svezzamento.",
                "Per via della protezione passiva delle IgG materne trasmesse per via placentare.",
                "Perché le cellule B vengono rimpiazzate temporaneamente dalle cellule B della milza materna.",
                "Perché il complemento compensa totalmente l'assenza di anticorpi per il primo anno."
            ],
            correct: 1
        },
        {
            q: "Qual è il rischio specifico della vaccinazione Sabin (virus vivo attenuato) in un paziente XLA?",
            options: [
                "L'insorgenza di una ipersensibilità di tipo I immediata.",
                "Il virus non trova recettori e viene eliminato senza indurre immunità.",
                "Il virus può proliferare, mutare e revertire al neurotropismo causando paralisi.",
                "L'attivazione eccessiva dei CTL che distruggono i motoneuroni."
            ],
            correct: 2
        },
        {
            q: "Quale difetto molecolare potrebbe mimare clinicamente la XLA in un paziente di sesso femminile?",
            options: [
                "Deficit autosomico recessivo di λ5 o Igα/Igβ.",
                "Deficit della catena gamma comune del recettore IL-2.",
                "Mutazione GOF di STAT1.",
                "Deficit di CD40L."
            ],
            correct: 0
        },
        {
            q: "Perché l'assenza di tonsille è un indizio diagnostico per la XLA?",
            options: [
                "Le tonsille sono atrofizzate dal passaggio continuo di virus non opsonizzati.",
                "Le tonsille sono composte per l'80-90% da cellule B, assenti in questi pazienti.",
                "Mancano i segnali infiammatori necessari per il richiamo dei linfociti T nel cavo orale.",
                "È un difetto di sviluppo embrionale non legato al sistema immunitario."
            ],
            correct: 1
        },
        {
            q: "Quale difetto del complemento mima la sintomatologia clinica della XLA riguardo ai batteri incapsulati?",
            options: [
                "Deficit di C1q che impedisce la via classica.",
                "Deficit di C3, fondamentale per l'opsonizzazione tramite iC3b e il legame con CR3.",
                "Deficit di C9 che impedisce la formazione del MAC.",
                "Deficit di Fattore H."
            ],
            correct: 1
        },
        {
            q: "Nella sindrome da assenza di CD40L, come si spiega l'espressione di IgM e IgD sulla superficie B?",
            options: [
                "Avviene tramite ricombinazione somatica mediata da AID.",
                "Tramite splicing alternativo di un unico trascritto VDJCμCδ.",
                "Le IgD non richiedono catene pesanti in questa sindrome.",
                "È un errore di traduzione proteica dovuto alla mancanza di T helper."
            ],
            correct: 1
        },
        {
            q: "Perché un paziente CD40L-deficiente produce anticorpi contro i gruppi sanguigni ma non contro il tetano?",
            options: [
                "I gruppi sanguigni sono antigeni T-indipendenti (zuccheri) che non richiedono CD40L.",
                "Il tetano richiede esclusivamente l'attivazione della via alternativa del complemento.",
                "I linfociti B per i gruppi sanguigni non necessitano dell'enzima AID.",
                "Perché il tossoide tetanico viene degradato troppo velocemente."
            ],
            correct: 0
        },
        {
            q: "Qual è il vantaggio delle IgG rispetto alle IgM nella protezione dai batteri piogeni?",
            options: [
                "Le IgG attivano solo la via alternativa, che è più rapida.",
                "Le IgG hanno una maggiore capacità di legare i recettori Fc sui fagociti.",
                "Le IgM non possono fissare il complemento in presenza di capsule.",
                "Le IgG stimolano la fagocitosi esclusivamente attraverso la via C3."
            ],
            correct: 1
        },
        {
            q: "Cosa suggerisce la suscettibilità dei topi SCID a Pneumocystis jirovecii?",
            options: [
                "Che i macrofagi non richiedono segnali dai linfociti T per il killing.",
                "Che l'attivazione dei macrofagi richiede il legame del CD40 al CD40L dei linfociti T.",
                "Che i linfociti B sono gli unici in grado di uccidere il parassita.",
                "Che il microrganismo infetta selettivamente i neutrofili."
            ],
            correct: 1
        },
        {
            q: "Nella sindrome del linfocita nudo, perché mancano i linfociti T CD4+?",
            options: [
                "Perché muoiono per apoptosi nel sangue periferico.",
                "La mancata interazione con MHC II sulle cellule epiteliali timiche impedisce la maturazione.",
                "Perché il TCR non può riarrangiare la catena beta.",
                "Perché i CD4+ si trasformano spontaneamente in CD8+."
            ],
            correct: 1
        },
        {
            q: "In un paziente con deficit di MHC II, perché il trapianto cutaneo viene comunque rigettato?",
            options: [
                "Il rigetto è mediato solo da anticorpi naturali.",
                "Le cellule T residue riconoscono le molecole MHC estranee non difettive del donatore.",
                "Le cellule NK riconoscono l'assenza di MHC II come segnale 'missing self'.",
                "Perché il trapianto cutaneo non richiede linfociti T per il rigetto."
            ],
            correct: 1
        },
        {
            q: "Perché i pazienti con deficit di MHC II rispondono normalmente alla Fitoemoagglutinina (PHA)?",
            options: [
                "Perché la PHA è un antigene T-indipendente.",
                "La PHA è un mitogeno che attiva i T in modo policlonale senza richiedere processazione MHC.",
                "Perché la PHA agisce solo sulle cellule NK.",
                "Perché le cellule B compensano il segnale mancante."
            ],
            correct: 1
        },
        {
            q: "Qual è la frequenza di attivazione dei linfociti T da parte di un Superantigene?",
            options: [
                "1 su 10^5-10^8 (oligonclonale).",
                "1 su 1 (tutti i linfociti).",
                "2-20% (basata sulla particolare Vβ espressa).",
                "Meno dello 0.01%."
            ],
            correct: 2
        },
        {
            q: "Come agisce molecolarmente un superantigene batterico (es. TSST-1)?",
            options: [
                "Si lega nella tasca dell'MHC I dopo essere stato processato dal proteasoma.",
                "Si lega direttamente alla catena Vβ del TCR e alle molecole MHC II all'esterno della tasca.",
                "Agisce come inibitore della sintesi proteica dei linfociti B.",
                "Blocca il segnale del CD28 impedendo la costimolazione."
            ],
            correct: 1
        },
        {
            q: "Come si può dimostrare sperimentalmente se una proteina è un superantigene?",
            options: [
                "Se induce la produzione di sole IgE.",
                "Se, colorata con fluoroforo, si lega a tutte le cellule esprimenti MHC II senza restrizione.",
                "Se causa la lisi osmotica dei globuli rossi.",
                "Se viene processata dai macrofagi in meno di 5 minuti."
            ],
            correct: 1
        },
        {
            q: "Qual è il meccanismo dell'apoptosi epatica nella Sindrome da Shock Tossico (TSS)?",
            options: [
                "Lisi diretta operata dalle tossine stafilococciche.",
                "Legame FasL (sui T attivati) con Fas (sugli epatociti) indotto dal massiccio rilascio di citochine.",
                "Infiltrazione massiva di neutrofili che rilasciano enzimi proteolitici.",
                "Mancanza di glucosio dovuta allo stress metabolico."
            ],
            correct: 1
        },
        {
            q: "Perché i pazienti con TSS spesso non sviluppano memoria immunitaria (anticorpi) contro la tossina?",
            options: [
                "La tossina è troppo piccola per essere riconosciuta dalle cellule B.",
                "I linfociti T Vβ-specifici diventano anergici e non forniscono 'help' ai linfociti B.",
                "Gli anticorpi vengono consumati istantaneamente dalla tossina residua.",
                "Il fegato danneggiato non produce più le frazioni proteiche delle Ig."
            ],
            correct: 1
        },
        {
            q: "Quale mutazione conferisce resistenza naturale all'infezione da HIV?",
            options: [
                "Mutazioni nei geni HLA di classe I.",
                "Mutazioni nei co-recettori CXCR4 e CCR5.",
                "Deficit totale di C3.",
                "Iper-espressione di STAT1."
            ],
            correct: 1
        },
        {
            q: "In caso di neutropenia, cosa indica un aspirato midollare ricco di precursori mieloidi?",
            options: [
                "Un difetto di produzione nel midollo osseo.",
                "Un'aumentata distruzione periferica dei neutrofili.",
                "Una leucemia mieloide acuta.",
                "Un'infezione virale cronica da EBV."
            ],
            correct: 1
        },
        {
            q: "Perché le trasfusioni di neutrofili sono raramente utilizzate?",
            options: [
                "Costo eccessivo della procedura.",
                "Emivita brevissima (8 ore nel sangue, 1 ora post-trasfusione) e rischio infiammatorio.",
                "Perché i neutrofili trasfusi attaccano i tessuti del ricevente.",
                "I neutrofili non possono essere isolati dal sangue intero."
            ],
            correct: 1
        },
        {
            q: "Perché la perdita del sito di ubiquitinazione del recettore G-CSF aumenta il rischio di leucemia?",
            options: [
                "Impedisce l'internalizzazione del recettore causandone l'iper-attivazione.",
                "Il recettore diventa sensibile alla lisi mediata dal complemento.",
                "Il midollo smette di produrre globuli rossi.",
                "Provoca la mutazione diretta del gene p53."
            ],
            correct: 0
        },
        {
            q: "Cosa succede nel test NBT in un paziente con Malattia Granulomatosa Cronica (CGD)?",
            options: [
                "I sali di nitroblu virano al blu intenso in tutti i neutrofili.",
                "I sali di nitroblu restano incolori per assenza di radicali superossido.",
                "I neutrofili esplodono per eccesso di acqua ossigenata.",
                "Si osserva una fluorescenza gialla al microscopio."
            ],
            correct: 1
        },
        {
            q: "Nella CGD, perché le madri portatrici hanno il 50% dei neutrofili funzionanti e il 50% no?",
            options: [
                "Per un difetto di penetranza genetica.",
                "A causa dell'inattivazione casuale del cromosoma X (Lyonizzazione).",
                "Perché i neutrofili sani istruiscono quelli malati.",
                "È un effetto dovuto all'età della madre."
            ],
            correct: 1
        },
        {
            q: "Perché lo Streptococcus pneumoniae non è pericoloso per i pazienti CGD?",
            options: [
                "Perché non viene fagocitato.",
                "È catalasi-negativo; il perossido batterico viene usato dal fagocita per il killing.",
                "Perché possiede una capsula che attiva spontaneamente la NADPH ossidasi.",
                "Viene ucciso esclusivamente dalle cellule NK."
            ],
            correct: 1
        },
        {
            q: "Perché i pazienti CGD hanno livelli di IgG sieriche più elevati del normale?",
            options: [
                "Perché perdono proteine dal rene.",
                "La stimolazione antigenica continua da parte dei microbi non uccisi induce iper-produzione di Ig.",
                "Perché le IgG sostituiscono funzionalmente i radicali liberi.",
                "È un errore di laboratorio tipico della patologia."
            ],
            correct: 1
        },
        {
            q: "Qual è il difetto immunologico alla base della Candidiasi Mucocutanea Cronica (CMC)?",
            options: [
                "Assenza totale di anticorpi IgA secretorie.",
                "Compromissione dell'asse IL-23/IL-17/IL-22 (risposta Th17).",
                "Eccessiva produzione di IFN-gamma.",
                "Deficit della catena alfa del complemento."
            ],
            correct: 1
        },
        {
            q: "Come si dimostra una mutazione 'Gain of Function' di STAT1?",
            options: [
                "Con la conta dei linfociti B nel sangue.",
                "Rilevando al citofluorimetro una fosforilazione prolungata di STAT1 dopo stimolo con IFN.",
                "Misurando i livelli di glucosio intracellulare.",
                "Valutando la produzione di radicali liberi con il test DHR."
            ],
            correct: 1
        },
        {
            q: "Qual è il meccanismo d'azione degli inibitori di JAK1 nella CMC con mutazione STAT1 GOF?",
            options: [
                "Bloccano la produzione di muco nelle mucose.",
                "Smorzano l'iper-attivazione di STAT1 permettendo a STAT3 di indurre Th17.",
                "Uccidono direttamente la Candida albicans.",
                "Aumentano la produzione di anticorpi IgE."
            ],
            correct: 1
        },
        {
            q: "Quale infezione è tipica dei pazienti con autoanticorpi anti-IFN-gamma?",
            options: [
                "Infezioni fulminanti da Meningococco.",
                "Criptococcosi (Cryptococcus neoformans) e micobatteriosi non tubercolari.",
                "Shock settico da Escherichia coli.",
                "Polmonite da Pneumococco."
            ],
            correct: 1
        }
    ];

    let currentQuestion = 0;
    let score = 0;
    const totalQ = quizData.length;

    const quizContent = document.getElementById('quiz-content');
    const checkBtn = document.getElementById('check-btn');
    const nextBtn = document.getElementById('next-btn');
    const restartBtn = document.getElementById('restart-btn');
    const feedback = document.getElementById('feedback');
    const progressBar = document.getElementById('progress-bar');
    const qCounter = document.getElementById('q-counter');
    const scoreBoard = document.getElementById('score-board');
    const finalScore = document.getElementById('final-score');

    function loadQuestion() {
        const data = quizData[currentQuestion];
        quizContent.innerHTML = `
            <div class="question-card active">
                <div class="question-text">${data.q}</div>
                <div class="options">
                    ${data.options.map((opt, i) => `
                        <div class="option" onclick="selectOption(${i})">${opt}</div>
                    `).join('')}
                </div>
            </div>
        `;
        qCounter.innerText = `Domanda ${currentQuestion + 1} / ${totalQ}`;
        progressBar.style.width = `${((currentQuestion) / totalQ) * 100}%`;
        checkBtn.style.display = 'block';
        nextBtn.style.display = 'none';
        feedback.innerText = "";
    }

    window.selectOption = function(index) {
        if (nextBtn.style.display === 'block') return;
        const options = document.querySelectorAll('.option');
        options.forEach(o => o.classList.remove('selected'));
        options[index].classList.add('selected');
    };

    checkBtn.onclick = () => {
        const selected = document.querySelector('.option.selected');
        if (!selected) {
            feedback.innerText = "⚠️ Seleziona una risposta prima di continuare!";
            feedback.style.color = "orange";
            return;
        }

        const options = document.querySelectorAll('.option');
        const data = quizData[currentQuestion];
        let selectedIdx = Array.from(options).indexOf(selected);

        if (selectedIdx === data.correct) {
            selected.classList.add('correct');
            feedback.innerText = "✅ Esatto!";
            feedback.style.color = "green";
            score++;
        } else {
            selected.classList.add('wrong');
            options[data.correct].classList.add('correct');
            feedback.innerText = "❌ Sbagliato.";
            feedback.style.color = "red";
        }

        checkBtn.style.display = 'none';
        nextBtn.style.display = 'block';
    };

    nextBtn.onclick = () => {
        currentQuestion++;
        if (currentQuestion < totalQ) {
            loadQuestion();
        } else {
            showScore();
        }
    };

    function showScore() {
        quizContent.style.display = 'none';
        nextBtn.style.display = 'none';
        qCounter.style.display = 'none';
        feedback.style.display = 'none';
        scoreBoard.style.display = 'block';
        progressBar.style.width = "100%";
        finalScore.innerText = `Hai risposto correttamente a ${score} domande su ${totalQ}.`;
        restartBtn.style.display = 'block';
    }

    restartBtn.onclick = () => {
        currentQuestion = 0;
        score = 0;
        quizContent.style.display = 'block';
        qCounter.style.display = 'block';
        feedback.style.display = 'block';
        scoreBoard.style.display = 'none';
        restartBtn.style.display = 'none';
        loadQuestion();
    };

    // Inizializzazione
    loadQuestion();
</script>

</body>
</html>
