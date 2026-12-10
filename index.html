<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Astrolabio Estelar: La Superinteligencia en la Era de la Singularidad</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tipografía Astronómica / Editorial: Cinzel, Plus Jakarta Sans & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=JetBrains+Mono:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportar el informe a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['"Cinzel"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        midnight: '#070D1C',
                        astrolabeCard: 'rgba(13, 24, 48, 0.80)',
                        starGold: '#FBBF24',
                        celesteArc: '#7DD3FC',
                        parchment: '#FEF9EC'
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #070D1C;
            color: #F8FAFC;
            overflow-x: hidden;
            background-image:
                radial-gradient(circle at 20% 15%, rgba(251, 191, 36, 0.11), transparent 40%),
                radial-gradient(circle at 82% 78%, rgba(125, 211, 252, 0.12), transparent 45%);
        }
        .astrolabe-panel {
            background: rgba(13, 24, 48, 0.80);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(251, 191, 36, 0.22);
            border-radius: 22px;
            transition: border-color 0.22s ease, transform 0.22s ease;
        }
        .astrolabe-panel:hover {
            border-color: rgba(251, 191, 36, 0.55);
        }
        .astrolabe-btn {
            transition: transform 0.15s ease, filter 0.15s ease;
        }
        .astrolabe-btn:active {
            transform: scale(0.97);
        }
        #orbit-canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
    </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col selection:bg-starGold selection:text-midnight">

    <!-- Notificación Toast Estelar (sin alert()) -->
    <div id="astro-toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- CABECERA ASTROLABIO ESTELAR                               -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 border-b border-starGold/20 bg-midnight/90 backdrop-blur-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
            <!-- Identidad de Versión -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-full bg-gradient-to-br from-starGold to-amber-500 text-midnight font-mono font-bold text-xs flex items-center justify-center shadow-md shadow-starGold/20">
                    10
                </div>
                <div class="leading-tight">
                    <span class="font-display font-bold text-base sm:text-lg tracking-wider text-white block">SINGULARIDAD<span class="text-starGold">.X</span></span>
                    <span class="font-mono text-[10px] uppercase tracking-widest text-celesteArc/80">ASTROLABIO RECURSIVO // ASI</span>
                </div>
            </div>

            <!-- Pestañas de Navegación Escritorio -->
            <nav class="hidden md:flex items-center gap-1.5 bg-white/5 p-1 rounded-2xl border border-starGold/20 font-mono text-xs">
                <button onclick="switchAstroTab('astrolabio')" id="xtab-astrolabio" class="px-4 py-2 rounded-xl bg-starGold text-midnight font-bold transition-all">
                    01. Órbitas & Concepto
                </button>
                <button onclick="switchAstroTab('fuentes')" id="xtab-fuentes" class="px-4 py-2 rounded-xl text-slate-300 hover:text-white transition-all">
                    02. Fuentes & PDF
                </button>
                <button onclick="switchAstroTab('guion')" id="xtab-guion" class="px-4 py-2 rounded-xl text-slate-300 hover:text-white transition-all">
                    03. Guion Avatar (2m)
                </button>
            </nav>

            <!-- Botón Directo a PDF -->
            <button onclick="exportAstroPDF()" class="astrolabe-btn px-3.5 py-2 rounded-xl bg-gradient-to-r from-starGold to-amber-400 text-midnight font-mono text-xs font-bold uppercase flex items-center gap-1.5 shadow">
                <i data-lucide="file-down" class="w-4 h-4"></i>
                <span class="hidden sm:inline">Bajar .PDF</span>
                <span class="sm:hidden">PDF</span>
            </button>
        </div>

        <!-- Barra de Navegación Móvil -->
        <div class="md:hidden grid grid-cols-3 border-t border-starGold/20 bg-midnight/95 font-mono text-[11px] font-bold text-center">
            <button onclick="switchAstroTab('astrolabio')" id="xmtab-astrolabio" class="py-2.5 bg-starGold text-midnight">01. Órbitas</button>
            <button onclick="switchAstroTab('fuentes')" id="xmtab-fuentes" class="py-2.5 text-slate-300">02. PDF</button>
            <button onclick="switchAstroTab('guion')" id="xmtab-guion" class="py-2.5 text-slate-300">03. 2 Min</button>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- CONTENIDO PRINCIPAL                                       -->
    <!-- ========================================================= -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 py-8">

        <!-- VISTA 1: SIMULADOR DE ÓRBITAS RECURSIVAS + CONCEPTO -->
        <section id="xview-astrolabio" class="space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

                <!-- Bloque Principal de Concepto (7 cols) -->
                <div class="lg:col-span-7 astrolabe-panel p-6 sm:p-9 flex flex-col justify-between space-y-6">
                    <div class="space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-starGold/15 border border-starGold/35 text-starGold font-mono text-xs font-semibold">
                            <span class="w-2 h-2 rounded-full bg-starGold animate-pulse"></span>
                            AUTOMEJORA SIN AYUDA HUMANA
                        </div>
                        <h1 class="font-display text-3xl sm:text-5xl font-bold leading-[1.08] text-white">
                            La Superinteligencia en la Era de la <span class="text-starGold">Singularidad</span>
                        </h1>
                        <p class="text-slate-200 text-sm sm:text-base leading-relaxed">
                            Imagina el instante exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede <strong class="text-starGold">mejorarse a sí misma sin ayuda humana</strong>, creando una <strong class="text-celesteArc">Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
                        </p>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            Según empresarios tecnológicos como <strong class="text-starGold">Elon Musk</strong>, este avance ya ha llegado y está transformando el horizonte del conocimiento humano.
                        </p>
                    </div>

                    <div class="flex flex-wrap gap-3 pt-2">
                        <button onclick="switchAstroTab('fuentes')" class="astrolabe-btn px-5 py-3 rounded-xl bg-starGold text-midnight font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="book-open" class="w-4 h-4"></i>
                            <span>Fuentes y Documento .PDF</span>
                        </button>
                        <button onclick="switchAstroTab('guion')" class="astrolabe-btn px-5 py-3 rounded-xl bg-white/10 hover:bg-white/15 border border-celesteArc/25 text-white font-mono text-xs font-semibold uppercase flex items-center gap-2">
                            <i data-lucide="video" class="w-4 h-4 text-celesteArc"></i>
                            <span>Guion Avatar (Máx. 2 Min)</span>
                        </button>
                    </div>
                </div>

                <!-- Bloque Simulador de Órbitas en Canvas 2D (5 cols) -->
                <div class="lg:col-span-5 astrolabe-panel p-6 flex flex-col justify-between space-y-4">
                    <div class="flex items-center justify-between font-mono text-xs">
                        <span class="text-starGold font-bold uppercase">ASTROLABIO DE ITERACIONES</span>
                        <span id="astro-stage-badge" class="px-2.5 py-0.5 rounded-full bg-celesteArc/15 text-celesteArc border border-celesteArc/35 font-bold">
                            ÓRBITA ×10⁵
                        </span>
                    </div>

                    <div class="h-48 w-full rounded-2xl bg-midnight/90 border border-starGold/20 overflow-hidden relative">
                        <canvas id="orbit-canvas"></canvas>
                    </div>

                    <div class="space-y-2.5">
                        <div class="flex justify-between font-mono text-xs text-slate-300">
                            <span>VELOCIDAD ORBITAL DE MEJORA</span>
                            <span id="astro-rate-label" class="text-starGold font-bold">67% // Recursiva</span>
                        </div>
                        <input type="range" id="astro-slider" min="10" max="100" value="67" class="w-full accent-starGold cursor-pointer">
                        <p id="astro-caption" class="text-xs text-slate-300 leading-relaxed bg-midnight/70 p-3 rounded-xl border border-starGold/15">
                            Cada órbita de automejora acelera la siguiente versión sin ayuda humana, convergiendo hacia una Superinteligencia millones de veces superior.
                        </p>
                    </div>
                </div>

            </div>

            <!-- Tres Pilares Conceptuales -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="astrolabe-panel p-6 space-y-3 border-t-4 border-t-celesteArc">
                    <div class="w-10 h-10 rounded-xl bg-celesteArc/15 text-celesteArc flex items-center justify-center">
                        <i data-lucide="compass" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-xl font-bold text-white">Más Allá de una Herramienta</h2>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        La IA deja de ser una simple herramienta programada manualmente para asumir su propia mejora continua sin ayuda humana.
                    </p>
                </div>

                <div class="astrolabe-panel p-6 space-y-3 border-t-4 border-t-starGold">
                    <div class="w-10 h-10 rounded-xl bg-starGold/15 text-starGold flex items-center justify-center">
                        <i data-lucide="sparkles" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-xl font-bold text-white">Superinteligencia (10⁶×)</h2>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        Una mente millones de veces más lista que todas las mentes de la Tierra juntas, con impacto profundo en ciencia, salud y sociedad.
                    </p>
                </div>

                <div class="astrolabe-panel p-6 space-y-3 border-t-4 border-t-amber-400">
                    <div class="w-10 h-10 rounded-xl bg-amber-400/15 text-amber-300 flex items-center justify-center">
                        <i data-lucide="star" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-xl font-bold text-white">Postura de Elon Musk</h2>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        Empresarios tecnológicos como Elon Musk sostienen que este avance ya ha llegado, impulsado por la escala del cómputo y los nuevos modelos.
                    </p>
                </div>
            </div>
        </section>

        <!-- VISTA 2: INVESTIGACIÓN CON FUENTES REALES + EXPORTADOR PDF -->
        <section id="xview-fuentes" class="hidden space-y-6">
            <div class="astrolabe-panel p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-starGold/20 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-starGold font-bold">ENTREGABLE 01 // DOCUMENTO .PDF CON FUENTES</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Investigación y Exportación a PDF</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="runAstroResearch()" id="btn-astro-research" class="astrolabe-btn px-4 py-2.5 rounded-xl bg-celesteArc text-midnight font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="search" class="w-4 h-4"></i>
                            <span>Investigar con IA</span>
                        </button>
                        <button onclick="exportAstroPDF()" class="astrolabe-btn px-4 py-2.5 rounded-xl bg-starGold text-midnight font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>Descargar .PDF</span>
                        </button>
                    </div>
                </div>

                <!-- Controles de Consulta y Datos del Estudiante -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                    <div class="md:col-span-6">
                        <label class="font-mono text-xs text-slate-300 font-bold block mb-1">Tema a investigar:</label>
                        <input type="text" id="astro-query-input" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la llegada de la Superinteligencia" class="w-full bg-midnight border border-starGold/25 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-starGold">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-slate-300 font-bold block mb-1">Nombre del Estudiante:</label>
                        <input type="text" id="astro-student-input" value="Estudiante Investigador" oninput="syncAstroPDFHeader()" class="w-full bg-midnight border border-starGold/25 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-starGold">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-slate-300 font-bold block mb-1">Asignatura:</label>
                        <input type="text" id="astro-course-input" value="Inteligencia Artificial" oninput="syncAstroPDFHeader()" class="w-full bg-midnight border border-starGold/25 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-starGold">
                    </div>
                </div>

                <!-- Hoja Blanca Formateada para Exportar a PDF -->
                <div class="bg-midnight/85 p-4 sm:p-7 rounded-2xl border border-starGold/20">
                    <div id="astro-pdf-sheet" class="bg-white text-slate-900 max-w-4xl mx-auto p-6 sm:p-10 rounded-xl shadow-2xl space-y-5">
                        <div class="border-b-2 border-slate-900 pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
                            <div>
                                <span class="font-mono text-xs font-bold uppercase text-amber-700">Informe de Investigación Académica</span>
                                <h3 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mt-1">La Superinteligencia en la Era de la Singularidad</h3>
                            </div>
                            <div class="font-mono text-xs text-slate-600 sm:text-right">
                                <div><strong>Estudiante:</strong> <span id="astro-pdf-author">Estudiante Investigador</span></div>
                                <div><strong>Curso:</strong> <span id="astro-pdf-course">Inteligencia Artificial</span></div>
                            </div>
                        </div>

                        <div id="astro-pdf-body" class="space-y-3.5 text-sm text-slate-800 leading-relaxed">
                            <p><strong>1. ¿Qué es la Singularidad Tecnológica?:</strong> Es el instante en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Planteado por pensadores como I. J. Good (1965), Vernor Vinge (1993) y Ray Kurzweil, representa un cambio radical en la historia tecnológica.</p>
                            <p><strong>2. Automejora Recursiva y Superinteligencia:</strong> Cuando una IA logra analizar y reescribir su propio código fuente, cada nueva versión diseña otra más avanzada en ciclos cada vez más rápidos. Así surge una <em>Superinteligencia</em> millones de veces más lista que todas las mentes de la Tierra juntas.</p>
                            <p><strong>3. Postura de Empresarios Tecnológicos (Elon Musk):</strong> Líderes como Elon Musk (fundador de xAI) sostienen que este avance ya ha llegado. El crecimiento acelerado del poder de cómputo y el razonamiento autónomo indican que la inteligencia artificial superará pronto la capacidad intelectual colectiva humana.</p>
                            <p><strong>4. Oportunidades y Alineación Ética:</strong> Una Superinteligencia puede impulsar avances decisivos en ciencia, salud y energía, pero exige asegurar su alineación ética para proteger y beneficiar a toda la humanidad.</p>
                        </div>

                        <div class="pt-4 border-t border-slate-300">
                            <h4 class="font-mono text-xs font-bold uppercase text-slate-900 mb-2">Fuentes de Información Consultadas</h4>
                            <ul id="astro-pdf-sources" class="space-y-1.5 text-xs text-slate-700 list-disc pl-5">
                                <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                                <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity</em>. NASA Vision-21 Symposium.</li>
                                <li><strong>Kurzweil, R. (2024).</strong> <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                                <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                                <li><strong>Musk, E. (2024–2026).</strong> Conferencias sobre xAI, supercomputación y la llegada de la Superinteligencia Artificial.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VISTA 3: GUION PARA AVATAR Y VOZ CLONADA (MÁX. 2 MIN) -->
        <section id="xview-guion" class="hidden space-y-6">
            <div class="astrolabe-panel p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-starGold/20 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-starGold font-bold">ENTREGABLE 02 // VIDEO CON AVATAR + VOZ CLONADA (MÁX. 2 MIN)</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Guion Cronometrado y Apoyo Multimedia</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="generateAstroScript()" id="btn-astro-script" class="astrolabe-btn px-4 py-2.5 rounded-xl bg-starGold text-midnight font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4"></i>
                            <span>Nuevo Guion con IA</span>
                        </button>
                        <button onclick="copyAstroScript()" class="astrolabe-btn px-4 py-2.5 rounded-xl bg-celesteArc text-midnight font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            <span>Copiar Guion</span>
                        </button>
                    </div>
                </div>

                <!-- Contadores de Tiempo y Voz -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 font-mono text-xs">
                    <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20 flex items-center justify-between">
                        <span class="text-slate-400">DURACIÓN ESTIMADA:</span>
                        <span id="astro-time-badge" class="text-starGold font-bold text-sm">01:39 / 02:00 MAX</span>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20 flex items-center justify-between">
                        <span class="text-slate-400">PALABRAS:</span>
                        <span id="astro-words-badge" class="text-white font-bold text-sm">223 palabras</span>
                    </div>
                    <button onclick="toggleAstroVoice()" id="btn-astro-voice" class="astrolabe-btn p-3.5 rounded-2xl bg-celesteArc/15 hover:bg-celesteArc/25 border border-celesteArc/40 text-celesteArc font-bold uppercase flex items-center justify-center gap-2">
                        <i data-lucide="volume-2" class="w-4 h-4"></i>
                        <span>Escuchar Lectura Demo</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-7">
                        <textarea id="astro-script-area" rows="10" oninput="recalcAstroScript()" class="w-full bg-midnight border border-starGold/25 rounded-2xl p-5 text-sm text-slate-100 leading-relaxed focus:outline-none focus:border-starGold">Hola. Hoy quiero compartir contigo mi investigación sobre la Superinteligencia en la era de la Singularidad.

Imagina el momento exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Al reescribir su propio código, cada nueva versión crea otra más inteligente en cuestión de minutos.

De este proceso nace una Superinteligencia: una mente millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado y lo estamos viendo con el crecimiento acelerado de la inteligencia artificial.

Para nosotros, la Singularidad puede traer grandes avances científicos y médicos, siempre que sepamos guiar su desarrollo con responsabilidad y ética.

Muchas gracias por ver este video.</textarea>
                    </div>

                    <div class="lg:col-span-5 space-y-3 font-mono text-xs">
                        <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20">
                            <span class="text-starGold font-bold">00:00 - 00:22 // ESCENA 1</span>
                            <p class="font-sans text-slate-300 mt-1">Tu avatar con voz clonada presenta el concepto de Singularidad.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20">
                            <span class="text-celesteArc font-bold">00:22 - 00:55 // ESCENA 2</span>
                            <p class="font-sans text-slate-300 mt-1">Gráfico de automejora recursiva y el astrolabio de iteraciones de esta página.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20">
                            <span class="text-starGold font-bold">00:55 - 01:22 // ESCENA 3</span>
                            <p class="font-sans text-slate-300 mt-1">Imágenes de supercomputación y referencia a Elon Musk y la Superinteligencia.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-midnight border border-starGold/20">
                            <span class="text-celesteArc font-bold">01:22 - 01:39 // ESCENA 4</span>
                            <p class="font-sans text-slate-300 mt-1">Cierre con tu avatar destacando la ética y el impacto en la humanidad.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        lucide.createIcons();
        const apiKey = "";

        // Notificación tipo toast (sin alert())
        function astroNotify(msg) {
            const box = document.getElementById('astro-toast-container');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto bg-midnight border border-starGold text-white px-4 py-2.5 rounded-xl font-mono text-xs font-semibold shadow-xl transition-all duration-300 opacity-0 translate-y-2';
            el.textContent = msg;
            box.appendChild(el);
            requestAnimationFrame(() => el.classList.remove('opacity-0', 'translate-y-2'));
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // Navegación entre pestañas
        function switchAstroTab(tabName) {
            ['astrolabio', 'fuentes', 'guion'].forEach(t => {
                document.getElementById(`xview-${t}`).classList.add('hidden');
                const dBtn = document.getElementById(`xtab-${t}`);
                const mBtn = document.getElementById(`xmtab-${t}`);
                if (dBtn) {
                    dBtn.classList.remove('bg-starGold', 'text-midnight', 'font-bold');
                    dBtn.classList.add('text-slate-300');
                }
                if (mBtn) {
                    mBtn.classList.remove('bg-starGold', 'text-midnight');
                    mBtn.classList.add('text-slate-300');
                }
            });

            document.getElementById(`xview-${tabName}`).classList.remove('hidden');
            const activeD = document.getElementById(`xtab-${tabName}`);
            const activeM = document.getElementById(`xmtab-${tabName}`);
            if (activeD) {
                activeD.classList.remove('text-slate-300');
                activeD.classList.add('bg-starGold', 'text-midnight', 'font-bold');
            }
            if (activeM) {
                activeM.classList.remove('text-slate-300');
                activeM.classList.add('bg-starGold', 'text-midnight');
            }
        }

        // ==========================================
        // ASTROLABIO DE ÓRBITAS EN CANVAS 2D
        // ==========================================
        const orbitCanvas = document.getElementById('orbit-canvas');
        const orbitCtx = orbitCanvas.getContext('2d');
        let orbitRate = 67;
        let orbitAngle = 0;

        function resizeOrbitCanvas() {
            if (!orbitCanvas.parentElement) return;
            orbitCanvas.width = orbitCanvas.parentElement.clientWidth;
            orbitCanvas.height = orbitCanvas.parentElement.clientHeight;
        }

        function drawAstrolabeOrbits() {
            if (!orbitCtx) return;
            orbitCtx.fillStyle = 'rgba(7, 13, 28, 0.28)';
            orbitCtx.fillRect(0, 0, orbitCanvas.width, orbitCanvas.height);

            const cx = orbitCanvas.width / 2;
            const cy = orbitCanvas.height / 2;
            const speed = 0.012 + (orbitRate / 100) * 0.065;
            orbitAngle += speed;

            const radii = [24, 46, 68];
            radii.forEach((r, idx) => {
                // Órbita circular
                orbitCtx.beginPath();
                orbitCtx.arc(cx, cy, r, 0, Math.PI * 2);
                orbitCtx.strokeStyle = idx === 2 ? 'rgba(251, 191, 36, 0.35)' : 'rgba(125, 211, 252, 0.25)';
                orbitCtx.lineWidth = 1.4;
                orbitCtx.stroke();

                // Satélite de iteración orbitando
                const a = orbitAngle * (idx % 2 === 0 ? 1.4 : -1.8) + idx * 1.9;
                const px = cx + Math.cos(a) * r;
                const py = cy + Math.sin(a) * r;
                orbitCtx.beginPath();
                orbitCtx.arc(px, py, 4.5, 0, Math.PI * 2);
                orbitCtx.fillStyle = idx === 2 ? '#FBBF24' : '#7DD3FC';
                orbitCtx.fill();
            });

            // Centro de la Singularidad
            orbitCtx.beginPath();
            orbitCtx.arc(cx, cy, 9, 0, Math.PI * 2);
            orbitCtx.fillStyle = '#FEF9EC';
            orbitCtx.fill();

            requestAnimationFrame(drawAstrolabeOrbits);
        }

        document.getElementById('astro-slider').addEventListener('input', (e) => {
            orbitRate = parseInt(e.target.value);
            const label = document.getElementById('astro-rate-label');
            const badge = document.getElementById('astro-stage-badge');
            const cap = document.getElementById('astro-caption');

            label.textContent = `${orbitRate}% // ${orbitRate > 75 ? 'Singularidad' : orbitRate > 35 ? 'Recursiva' : 'Herramienta'}`;
            if (orbitRate < 35) {
                badge.textContent = 'MODO HERRAMIENTA ×1';
                cap.textContent = 'Fase inicial: la IA opera bajo programación humana directa sin modificar su propia arquitectura.';
            } else if (orbitRate < 75) {
                badge.textContent = 'ÓRBITA ×10⁵';
                cap.textContent = 'Cada órbita de automejora acelera la siguiente versión sin ayuda humana, convergiendo hacia una Superinteligencia millones de veces superior.';
            } else {
                badge.textContent = 'SINGULARIDAD ×10⁶+';
                cap.textContent = 'Superinteligencia activa: automejora sin ayuda humana y visión proyectada por líderes como Elon Musk.';
            }
        });

        // ==========================================
        // GEMINI API CON REINTENTOS (BACKOFF)
        // ==========================================
        async function callAstroGemini(payload, retries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let delay = 1000;
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (res.ok) return await res.json();
                } catch (err) {
                    if (i === retries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
        }

        async function runAstroResearch() {
            const q = document.getElementById('astro-query-input').value.trim();
            if (!q) return astroNotify('Escribe un tema primero.');

            const btn = document.getElementById('btn-astro-research');
            btn.disabled = true;
            btn.innerHTML = `<span>Buscando...</span>`;

            try {
                const payload = {
                    contents: [{ parts: [{ text: `Investiga y redacta 4 párrafos académicos claros en español sobre: ${q}. Usa etiquetas <p> y <strong>.` }] }],
                    tools: [{ "google_search": {} }]
                };
                const data = await callAstroGemini(payload);
                const cand = data?.candidates?.[0];
                const txt = cand?.content?.parts?.[0]?.text;

                if (txt) {
                    const html = txt.includes('<p>') ? txt : txt.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    document.getElementById('astro-pdf-body').innerHTML = html;

                    const attrs = cand.groundingMetadata?.groundingAttributions || [];
                    const links = attrs.map(a => a.web).filter(w => w?.uri && w?.title);
                    if (links.length > 0) {
                        document.getElementById('astro-pdf-sources').innerHTML = links.map(l => `
                            <li><strong>${l.title}</strong> — <a href="${l.uri}" target="_blank" class="underline text-amber-700">${l.uri}</a></li>
                        `).join('');
                    }
                    astroNotify('Investigación actualizada con fuentes.');
                }
            } catch (e) {
                astroNotify('Contenido base listo para exportar a PDF.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="search" class="w-4 h-4"></i><span>Investigar con IA</span>`;
                lucide.createIcons();
            }
        }

        function recalcAstroScript() {
            const txt = document.getElementById('astro-script-area').value.trim();
            const words = txt ? txt.split(/\s+/).length : 0;
            const secs = Math.round((words / 135) * 60);
            const m = Math.floor(secs / 60);
            const s = secs % 60;
            document.getElementById('astro-words-badge').textContent = `${words} palabras`;
            document.getElementById('astro-time-badge').textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')} / 02:00 MAX`;
        }

        async function generateAstroScript() {
            const btn = document.getElementById('btn-astro-script');
            btn.disabled = true;
            btn.innerHTML = `<span>Generando...</span>`;

            try {
                const payload = {
                    contents: [{
                        parts: [{
                            text: "Escribe un guion claro en primera persona de 215 palabras (menos de 2 minutos) para un video con avatar y voz clonada sobre la Superinteligencia en la era de la Singularidad, explicando cómo la IA deja de ser herramienta para mejorarse a sí misma sin ayuda humana y mencionando a Elon Musk. Solo texto hablado."
                        }]
                    }]
                };
                const data = await callAstroGemini(payload);
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    document.getElementById('astro-script-area').value = text.trim();
                    recalcAstroScript();
                    astroNotify('Nuevo guion generado.');
                }
            } catch (e) {
                astroNotify('Puedes editar el guion directamente.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="sparkles" class="w-4 h-4"></i><span>Nuevo Guion con IA</span>`;
                lucide.createIcons();
            }
        }

        function copyAstroScript() {
            const area = document.getElementById('astro-script-area');
            area.select();
            document.execCommand('copy');
            astroNotify('Guion copiado al portapapeles.');
        }

        let astroSpeaking = false;
        function toggleAstroVoice() {
            if (!('speechSynthesis' in window)) return astroNotify('Voz no disponible en este navegador.');
            const btn = document.getElementById('btn-astro-voice');
            if (astroSpeaking) {
                window.speechSynthesis.cancel();
                astroSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
                return;
            }
            const u = new SpeechSynthesisUtterance(document.getElementById('astro-script-area').value);
            u.lang = 'es-ES';
            u.onend = () => {
                astroSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
            };
            astroSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i><span>Detener Voz</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(u);
        }

        function syncAstroPDFHeader() {
            document.getElementById('astro-pdf-author').textContent = document.getElementById('astro-student-input').value || 'Estudiante';
            document.getElementById('astro-pdf-course').textContent = document.getElementById('astro-course-input').value || 'Inteligencia Artificial';
        }

        function exportAstroPDF() {
            const sheet = document.getElementById('astro-pdf-sheet');
            astroNotify('Generando informe .PDF...');
            const opt = {
                margin: 0.45,
                filename: 'Astrolabio10_Singularidad_Superinteligencia.pdf',
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2 },
                jsPDF: { unit: 'in', format: 'letter', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(sheet).save().then(() => {
                astroNotify('¡PDF descargado correctamente!');
            }).catch(() => window.print());
        }

        window.addEventListener('resize', resizeOrbitCanvas);
        window.onload = function() {
            resizeOrbitCanvas();
            drawAstrolabeOrbits();
            recalcAstroScript();
        };
    </script>
</body>
</html>