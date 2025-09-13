<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz Rap Français - Teste tes connaissances !</title>
    
    <!-- React et dépendances depuis CDN -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://unpkg.com/lucide-react@latest/dist/umd/lucide-react.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Exo+2:wght@300;400;600;700&family=Rajdhani:wght@400;600;700&display=swap" rel="stylesheet">
    
    <!-- Meta tags SEO -->
    <meta name="description" content="Quiz interactif sur les plus grands titres du rap français ! 3 niveaux de difficulté, des classiques aux hits underground.">
    <meta name="keywords" content="quiz rap français, IAM, MC Solaar, Booba, PNL, musique française, jeu musical">
    <meta name="author" content="Quiz Rap FR">
    
    <!-- Open Graph -->
    <meta property="og:title" content="Quiz Rap Français - Teste tes connaissances !">
    <meta property="og:description" content="Quiz interactif avec 3 niveaux : des classiques incontournables aux perles underground du rap français">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://via.placeholder.com/1200x630/4C1D95/FFD700?text=QUIZ+RAP+FRANÇAIS">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quiz Rap Français">
    <meta name="twitter:description" content="Testez vos connaissances sur les classiques du rap français !">
    
    <!-- Favicon -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🎤</text></svg>">
    
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Exo 2', system-ui, sans-serif;
            overflow-x: hidden;
        }
        
        /* Loading screen */
        .loading {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #581c87, #1e3a8a, #312e81);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
        }
        
        .loading-text {
            color: white;
            font-family: 'Orbitron', monospace;
            font-size: 2rem;
            animation: pulse 1.5s ease-in-out infinite alternate;
        }
        
        @keyframes pulse {
            from { opacity: 0.6; }
            to { opacity: 1; }
        }
        
        /* Styles pour éviter les conflits Tailwind */
        .custom-font-orbitron { font-family: 'Orbitron', monospace; }
        .custom-font-rajdhani { font-family: 'Rajdhani', sans-serif; }
        .custom-font-exo { font-family: 'Exo 2', sans-serif; }
    </style>
</head>
<body>
    <!-- Loading screen -->
    <div id="loading" class="loading">
        <div class="loading-text">🎵 LOADING RAP QUIZ... 🎵</div>
    </div>

    <!-- Container principal -->
    <div id="rap-quiz-root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;
        const { Music, Trophy, RotateCcw, Star, Volume2 } = LucideReact;

        const RapFrancaisQuiz = () => {
            const [currentQuestion, setCurrentQuestion] = useState(0);
            const [score, setScore] = useState(0);
            const [selectedAnswer, setSelectedAnswer] = useState('');
            const [showResult, setShowResult] = useState(false);
            const [gameFinished, setGameFinished] = useState(false);
            const [difficulty, setDifficulty] = useState('facile');
            const [timeLeft, setTimeLeft] = useState(15);
            const [timerActive, setTimerActive] = useState(false);

            // Masquer l'écran de loading au chargement
            useEffect(() => {
                const loadingScreen = document.getElementById('loading');
                if (loadingScreen) {
                    setTimeout(() => {
                        loadingScreen.style.display = 'none';
                    }, 1500);
                }
            }, []);

            const questions = {
                facile: [
                    {
                        artist: "IAM",
                        hint: "Classique marseillais sur le thème de l'école",
                        options: ["Petit Frère", "L'École du Micro d'Argent", "Je danse le Mia", "Nés sous la même étoile"],
                        correct: "L'École du Micro d'Argent"
                    },
                    {
                        artist: "MC Solaar",
                        hint: "Titre mythique avec un jeu de mots sur Caroline",
                        options: ["Bouge de là", "Caroline", "Prose Combat", "Nouveau Western"],
                        correct: "Caroline"
                    },
                    {
                        artist: "Suprême NTM",
                        hint: "Hymne de la banlieue parisienne",
                        options: ["Le Monde de demain", "Ma Benz", "Laisse pas traîner ton fils", "Seine Saint-Denis Style"],
                        correct: "Laisse pas traîner ton fils"
                    },
                    {
                        artist: "Booba",
                        hint: "Titre qui évoque la richesse et le luxe",
                        options: ["Kalash", "Tallac", "Numero 10", "Temps Mort"],
                        correct: "Tallac"
                    },
                    {
                        artist: "Stromae",
                        hint: "Hit planétaire sur un père absent",
                        options: ["Alors on Danse", "Papaoutai", "Formidable", "Tous les Mêmes"],
                        correct: "Papaoutai"
                    }
                ],
                moyen: [
                    {
                        artist: "Oxmo Puccino",
                        hint: "Titre poétique sur l'amour maternel",
                        options: ["Mama Lova", "L'Enfant Seul", "Mourir 1000 fois", "Opera Puccino"],
                        correct: "Mama Lova"
                    },
                    {
                        artist: "Kery James",
                        hint: "Morceau engagé contre le racisme",
                        options: ["À l'ombre du show business", "Si c'était à refaire", "Lettre à la République", "Réel"],
                        correct: "Lettre à la République"
                    },
                    {
                        artist: "Soprano",
                        hint: "Titre autobiographique sur ses origines",
                        options: ["En Feu", "Roule", "Puisqu'il faut vivre", "Le Diable ne s'habille plus en Prada"],
                        correct: "Puisqu'il faut vivre"
                    },
                    {
                        artist: "Maître Gims",
                        hint: "Hit international avec des sonorités africaines",
                        options: ["Bella", "Est-ce que tu m'aimes", "Sapés comme jamais", "Zombie"],
                        correct: "Bella"
                    },
                    {
                        artist: "PNL",
                        hint: "Titre mélancolique du duo de Corbeil",
                        options: ["Au DD", "DA", "Onizuka", "Bené"],
                        correct: "Au DD"
                    }
                ],
                difficile: [
                    {
                        artist: "Assassin",
                        hint: "Titre militant des pionniers du rap conscient français",
                        options: ["L'Homicide", "Shoota Babylone", "Écrire contre l'oubli", "Touche pas à ma planète"],
                        correct: "Shoota Babylone"
                    },
                    {
                        artist: "Lunatic",
                        hint: "Classique du rap français underground des années 90",
                        options: ["Le Crime Paie", "Civilisé", "Pas l'temps pour les regrets", "Group Therapy"],
                        correct: "Le Crime Paie"
                    },
                    {
                        artist: "113",
                        hint: "Tube des marseillais avec Neg'Marrons",
                        options: ["Tonton du Bled", "Dans le Club", "Les Princes de la Ville", "Jackpot"],
                        correct: "Tonton du Bled"
                    },
                    {
                        artist: "Rohff",
                        hint: "Morceau introspectif du rappeur de Vitry",
                        options: ["Get Down", "Manimal", "Qui est l'exemple", "La Puissance"],
                        correct: "Qui est l'exemple"
                    },
                    {
                        artist: "Diam's",
                        hint: "Titre personnel sur la dépression",
                        options: ["DJ", "La Boulette", "Jeune Demoiselle", "Dans ma bulle"],
                        correct: "Dans ma bulle"
                    }
                ]
            };

            const currentQuestions = questions[difficulty];

            // Timer effect
            useEffect(() => {
                let interval = null;
                if (timerActive && timeLeft > 0) {
                    interval = setInterval(() => {
                        setTimeLeft(time => time - 1);
                    }, 1000);
                } else if (timeLeft === 0 && !showResult) {
                    handleAnswer('');
                }
                return () => clearInterval(interval);
            }, [timerActive, timeLeft, showResult]);

            const startTimer = () => {
                setTimeLeft(15);
                setTimerActive(true);
            };

            const handleDifficultyChange = (newDifficulty) => {
                setDifficulty(newDifficulty);
                resetGame();
            };

            const handleAnswer = (answer) => {
                setSelectedAnswer(answer);
                setShowResult(true);
                setTimerActive(false);
                
                if (answer === currentQuestions[currentQuestion].correct) {
                    setScore(score + 1);
                }
                
                setTimeout(() => {
                    if (currentQuestion + 1 < currentQuestions.length) {
                        setCurrentQuestion(currentQuestion + 1);
                        setShowResult(false);
                        setSelectedAnswer('');
                        startTimer();
                    } else {
                        setGameFinished(true);
                    }
                }, 2000);
            };

            const resetGame = () => {
                setCurrentQuestion(0);
                setScore(0);
                setSelectedAnswer('');
                setShowResult(false);
                setGameFinished(false);
                setTimerActive(false);
                setTimeLeft(15);
            };

            const getScoreMessage = () => {
                const percentage = (score / currentQuestions.length) * 100;
                if (percentage >= 80) return "🔥 Expert du rap français ! Tu connais tes classiques !";
                if (percentage >= 60) return "👏 Pas mal ! Tu as de bonnes bases en rap français.";
                if (percentage >= 40) return "🎵 C'est un début, continue d'écouter du rap français !";
                return "📚 Il faut réviser tes classiques du rap français !";
            };

            const getDifficultyColor = (diff) => {
                if (diff === 'facile') return 'bg-green-500';
                if (diff === 'moyen') return 'bg-yellow-500';
                return 'bg-red-500';
            };

            if (!timerActive && !gameFinished && !showResult) {
                return (
                    <div className="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 p-4 relative overflow-hidden custom-font-exo"
                         style={{ 
                             backgroundImage: `url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.05'%3E%3Ccircle cx='30' cy='30' r='4'/%3E%3Ccircle cx='10' cy='10' r='2'/%3E%3Ccircle cx='50' cy='50' r='3'/%3E%3Cpath d='M20 20l5 5M40 10l5 5M10 40l5 5'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E")`
                         }}>
                        {/* Background musical elements */}
                        <div className="absolute inset-0 overflow-hidden pointer-events-none">
                            <div className="absolute top-10 left-10 text-white/10 text-6xl transform -rotate-12">🎤</div>
                            <div className="absolute top-32 right-20 text-white/10 text-5xl transform rotate-45">🎧</div>
                            <div className="absolute bottom-32 left-16 text-white/10 text-4xl transform rotate-12">🎵</div>
                            <div className="absolute bottom-20 right-32 text-white/10 text-5xl transform -rotate-30">🎶</div>
                            <div className="absolute top-1/2 left-1/4 text-white/5 text-8xl transform -rotate-45">♪</div>
                            <div className="absolute top-1/3 right-1/3 text-white/5 text-7xl transform rotate-30">♫</div>
                        </div>
                        
                        <div className="max-w-2xl mx-auto relative z-10">
                            <div className="text-center mb-8">
                                <div className="flex items-center justify-center gap-3 mb-4">
                                    <Music className="text-yellow-400" size={48} />
                                    <h1 className="text-5xl font-bold text-white tracking-wider custom-font-orbitron" 
                                        style={{ 
                                            textShadow: '0 0 20px rgba(255,255,0,0.5), 0 4px 8px rgba(0,0,0,0.3)',
                                            background: 'linear-gradient(45deg, #ffd700, #ffed4e, #fbbf24)',
                                            WebkitBackgroundClip: 'text',
                                            WebkitTextFillColor: 'transparent',
                                            backgroundClip: 'text'
                                        }}>
                                        RAP FR QUIZ
                                    </h1>
                                </div>
                                <p className="text-xl text-blue-200 font-medium tracking-wide custom-font-exo">
                                    Teste tes connaissances sur les plus grands titres !
                                </p>
                            </div>

                            <div className="bg-white/10 backdrop-blur-lg rounded-2xl p-8 mb-6 border border-white/20 shadow-2xl">
                                <h2 className="text-3xl font-bold text-white mb-6 text-center tracking-wide custom-font-rajdhani" 
                                    style={{ 
                                        textShadow: '0 2px 4px rgba(0,0,0,0.3)'
                                    }}>
                                    CHOISIS TON NIVEAU
                                </h2>
                                
                                <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
                                    {['facile', 'moyen', 'difficile'].map((diff) => (
                                        <button
                                            key={diff}
                                            onClick={() => handleDifficultyChange(diff)}
                                            className={`p-4 rounded-xl border-2 transition-all duration-300 ${
                                                difficulty === diff
                                                    ? `${getDifficultyColor(diff)} border-white text-white transform scale-105`
                                                    : 'bg-white/5 border-white/20 text-white/80 hover:bg-white/10 hover:border-white/40'
                                            }`}
                                        >
                                            <div className="text-lg font-bold capitalize tracking-wide custom-font-rajdhani">
                                                {diff}
                                            </div>
                                            <div className="text-sm mt-1 custom-font-exo">
                                                {diff === 'facile' && '⭐ Classiques incontournables'}
                                                {diff === 'moyen' && '⭐⭐ Connaisseurs'}
                                                {diff === 'difficile' && '⭐⭐⭐ Experts uniquement'}
                                            </div>
                                        </button>
                                    ))}
                                </div>

                                <div className="text-center">
                                    <button
                                        onClick={() => {
                                            startTimer();
                                        }}
                                        className="bg-gradient-to-r from-yellow-400 to-orange-500 hover:from-yellow-300 hover:to-orange-400 text-black font-bold py-4 px-8 rounded-xl text-xl transition-all duration-300 transform hover:scale-105 shadow-xl custom-font-orbitron"
                                        style={{ 
                                            textShadow: '0 2px 4px rgba(0,0,0,0.2)',
                                            boxShadow: '0 8px 25px rgba(255, 193, 7, 0.4)'
                                        }}>
                                        🎵 COMMENCER LE QUIZ
                                    </button>
                                </div>
                            </div>

                            <div className="bg-white/5 backdrop-blur-lg rounded-xl p-6 border border-white/10">
                                <h3 className="text-lg font-bold text-white mb-3 custom-font-rajdhani">📋 RÈGLES DU JEU</h3>
                                <ul className="text-blue-200 space-y-2 custom-font-exo">
                                    <li>• 5 questions par niveau</li>
                                    <li>• 15 secondes par question</li>
                                    <li>• Trouve le bon titre à partir de l'artiste et de l'indice</li>
                                    <li>• Plus le niveau est élevé, plus c'est difficile !</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                );
            }

            if (gameFinished) {
                return (
                    <div className="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 p-4 relative overflow-hidden custom-font-exo">
                        <div className="max-w-2xl mx-auto relative z-10">
                            <div className="bg-white/10 backdrop-blur-lg rounded-2xl p-8 text-center border border-white/20 shadow-2xl">
                                <Trophy className="mx-auto text-yellow-400 mb-4" size={64} />
                                <h2 className="text-4xl font-bold text-white mb-4 tracking-wider custom-font-orbitron" 
                                    style={{ 
                                        textShadow: '0 0 15px rgba(255,255,0,0.3)'
                                    }}>
                                    QUIZ TERMINÉ !
                                </h2>
                                
                                <div className="bg-white/10 rounded-xl p-6 mb-6">
                                    <div className="text-5xl font-bold text-yellow-400 mb-2 custom-font-orbitron">{score}/{currentQuestions.length}</div>
                                    <div className="text-xl text-blue-200 mb-4 custom-font-exo">{getScoreMessage()}</div>
                                    <div className="text-lg text-white custom-font-rajdhani">
                                        Niveau: <span className="capitalize font-bold">{difficulty}</span>
                                    </div>
                                </div>

                                <div className="flex gap-4 justify-center">
                                    <button
                                        onClick={resetGame}
                                        className="bg-gradient-to-r from-green-500 to-green-600 hover:from-green-400 hover:to-green-500 text-white font-bold py-3 px-6 rounded-xl transition-all duration-300 transform hover:scale-105 flex items-center gap-2 custom-font-rajdhani"
                                    >
                                        <RotateCcw size={20} />
                                        REJOUER
                                    </button>
                                    
                                    <button
                                        onClick={() => {
                                            setGameFinished(false);
                                            resetGame();
                                        }}
                                        className="bg-gradient-to-r from-purple-500 to-purple-600 hover:from-purple-400 hover:to-purple-500 text-white font-bold py-3 px-6 rounded-xl transition-all duration-300 transform hover:scale-105 flex items-center gap-2 custom-font-rajdhani"
                                    >
                                        <Star size={20} />
                                        CHANGER NIVEAU
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                );
            }

            const question = currentQuestions[currentQuestion];

            return (
                <div className="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 p-4 relative overflow-hidden custom-font-exo">
                    <div className="max-w-2xl mx-auto relative z-10">
                        {/* Header */}
                        <div className="flex justify-between items-center mb-6">
                            <div className="flex items-center gap-3">
                                <Music className="text-yellow-400" size={32} />
                                <span className="text-white font-bold text-xl tracking-wide custom-font-orbitron">
                                    RAP FR QUIZ
                                </span>
                            </div>
                            <div className="text-white">
                                <span className="bg-white/20 px-3 py-1 rounded-full font-medium custom-font-rajdhani">
                                    {currentQuestion + 1}/{currentQuestions.length}
                                </span>
                            </div>
                        </div>

                        {/* Timer */}
                        <div className="bg-white/10 backdrop-blur-lg rounded-xl p-4 mb-6 border border-white/20 shadow-lg">
                            <div className="flex items-center justify-between mb-2">
                                <span className="text-white font-medium custom-font-exo">Temps restant</span>
                                <span className={`font-bold text-xl ${timeLeft <= 5 ? 'text-red-400' : 'text-yellow-400'} custom-font-orbitron`}>
                                    {timeLeft}s
                                </span>
                            </div>
                            <div className="w-full bg-white/20 rounded-full h-2">
                                <div 
                                    className={`h-2 rounded-full transition-all duration-1000 ${
                                        timeLeft <= 5 ? 'bg-red-500' : 'bg-yellow-400'
                                    }`}
                                    style={{ width: `${(timeLeft / 15) * 100}%` }}
                                ></div>
                            </div>
                        </div>

                        {/* Question */}
                        <div className="bg-white/10 backdrop-blur-lg rounded-2xl p-8 mb-6 border border-white/20 shadow-2xl">
                            <div className="text-center mb-6">
                                <div className="bg-gradient-to-r from-yellow-400 to-orange-500 text-black font-bold py-2 px-4 rounded-xl inline-block mb-4 shadow-lg custom-font-rajdhani"
                                     style={{ 
                                         textShadow: '0 1px 2px rgba(0,0,0,0.2)'
                                     }}>
                                    <Volume2 className="inline mr-2" size={20} />
                                    {question.artist}
                                </div>
                                <h2 className="text-3xl font-bold text-white mb-2 tracking-wide custom-font-orbitron" 
                                    style={{ 
                                        textShadow: '0 2px 4px rgba(0,0,0,0.3)'
                                    }}>
                                    QUEL EST CE TITRE ?
                                </h2>
                                <p className="text-lg text-blue-200 italic custom-font-exo">"{question.hint}"</p>
                            </div>

                            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                                {question.options.map((option, index) => {
                                    let buttonClass = "p-4 rounded-xl border-2 text-left transition-all duration-300 transform hover:scale-105";
                                    
                                    if (showResult) {
                                        if (option === question.correct) {
                                            buttonClass += " bg-green-500 border-green-400 text-white";
                                        } else if (option === selectedAnswer && option !== question.correct) {
                                            buttonClass += " bg-red-500 border-red-400 text-white";
                                        } else {
                                            buttonClass += " bg-white/10 border-white/20 text-white/60";
                                        }
                                    } else {
                                        buttonClass += " bg-white/10 border-white/20 text-white hover:bg-white/20 hover:border-white/40";
                                    }

                                    return (
                                        <button
                                            key={index}
                                            onClick={() => !showResult && handleAnswer(option)}
                                            disabled={showResult}
                                            className={buttonClass}
                                        >
                                            <div className="font-bold text-lg custom-font-rajdhani">{option}</div>
                                        </button>
                                    );
                                })}
                            </div>

                            {showResult && (
                                <div className="mt-6 text-center">
                                    <div className={`text-xl font-bold ${
                                        selectedAnswer === question.correct ? 'text-green-400' : 'text-red-400'
                                    } custom-font-orbitron`}>
                                        {selectedAnswer === question.correct ? '🎉 CORRECT !' : '❌ INCORRECT'}
                                    </div>
                                    {selectedAnswer !== question.correct && (
                                        <div className="text-white mt-2 custom-font-exo">
                                            La bonne réponse était: <span className="font-bold text-green-400">{question.correct}</span>
                                        </div>
                                    )}
                                </div>
                            )}
                        </div>

                        {/* Score */}
                        <div className="bg-white/5 backdrop-blur-lg rounded-xl p-4 text-center border border-white/10">
                            <div className="text-white custom-font-exo">
                                Score: <span className="font-bold text-yellow-400 text-xl tracking-wider custom-font-orbitron">
                                    {score}/{currentQuestions.length}
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            );
        };

        // Rendu dans le DOM
        ReactDOM.render(<RapFrancaisQuiz />, document.getElementById('rap-quiz-root'));
    </script>
</body>
</html>
