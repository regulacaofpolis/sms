[index.html](https://github.com/user-attachments/files/36327253/index.html)
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Regulação SMS Floripa - Secretaria Municipal de Saúde de Florianópolis</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com">
    // Abre as gavetas quando o usuário acessa FAQ ou Downloads pelo menu/âncoras.
    function abrirGavetaDaAncora() {
        const id = window.location.hash.replace('#', '');
        if (id === 'faq' || id === 'downloads') {
            const drawer = document.getElementById('drawer-' + id);
            if (drawer) drawer.open = true;
        }
    }
    window.addEventListener('hashchange', abrirGavetaDaAncora);
    document.addEventListener('DOMContentLoaded', abrirGavetaDaAncora);
    document.addEventListener('click', function(event) {
        const anchor = event.target.closest('a[href]');
        if (!anchor) return;
        const hash = anchor.hash;
        if (hash === '#faq' || hash === '#downloads') {
            const drawer = document.getElementById('drawer-' + hash.slice(1));
            if (drawer) drawer.open = true;
        }
    });
</script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            500: '#0284c7',
                            600: '#0270a9', // Matched blue hue from logo image
                            700: '#035887',
                            800: '#0c4a6e',
                            900: '#0a3854',
                        },
                        navtext: '#2b4257'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    
    // Abre as gavetas quando o usuário acessa FAQ ou Downloads pelo menu/âncoras.
    function abrirGavetaDaAncora() {
        const id = window.location.hash.replace('#', '');
        if (id === 'faq' || id === 'downloads') {
            const drawer = document.getElementById('drawer-' + id);
            if (drawer) drawer.open = true;
        }
    }
    window.addEventListener('hashchange', abrirGavetaDaAncora);
    document.addEventListener('DOMContentLoaded', abrirGavetaDaAncora);
    document.addEventListener('click', function(event) {
        const anchor = event.target.closest('a[href]');
        if (!anchor) return;
        const hash = anchor.hash;
        if (hash === '#faq' || hash === '#downloads') {
            const drawer = document.getElementById('drawer-' + hash.slice(1));
            if (drawer) drawer.open = true;
        }
    });
</script>
</head>
<body id="topo" class="bg-slate-50 text-slate-800 font-sans antialiased flex flex-col min-h-screen">

    <div class="bg-brand-900 text-white text-xs py-2 px-4 border-b border-brand-800/50">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <span class="bg-amber-400 text-slate-900 font-bold px-2 py-0.5 rounded text-[10px] uppercase">Oficial</span>
                <span>Secretaria Municipal de Saúde — Prefeitura de Florianópolis</span>
            </div>
            <div class="hidden md:flex items-center space-x-4">
                <a href="#noticias" class="hover:underline flex items-center gap-1"><i class="fa-solid fa-bullhorn"></i> Avisos & Notícias</a>
            </div>
        </div>
    </div>

    <header class="bg-white border-b border-slate-200 sticky top-0 z-50 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                
                <!-- Logo Block (Matching image: Rounded Blue Box + Title + Subtitle) -->
                <a href="#topo" class="flex items-center space-x-3.5 group">
                    <div class="bg-brand-600 text-white w-12 h-12 rounded-xl flex items-center justify-center text-2xl shadow-sm group-hover:bg-brand-700 transition-colors">
                        <i class="fa-solid fa-hospital-user"></i>
                    </div>
                    <div class="flex flex-col">
                        <span class="text-xl font-extrabold text-[#0c3a5e] tracking-tight leading-tight group-hover:text-brand-600 transition-colors">Regulação Floripa</span>
                        <span class="text-xs text-slate-500 font-medium tracking-normal">Gerência de Regulação - SMS Florianópolis</span>
                    </div>
                </a>

                <!-- Desktop Navigation Menu (Matching requested labels & dropdown) -->
                <nav class="hidden lg:flex items-center space-x-6 text-sm font-semibold text-navtext">
                    <a href="#topo" class="hover:text-brand-600 transition-colors py-2">Início</a>
                    <a href="#noticias" class="hover:text-brand-600 transition-colors py-2">Notícias</a>

                    <!-- Submenu Dropdown: Ofertas de Serviços e Protocolos de Acesso -->
                    <div class="relative group py-2">
                        <button class="flex items-center gap-1.5 hover:text-brand-600 transition-colors focus:outline-none">
                            <span>Ofertas de Serviços e Protocolos de Acesso</span>
                            <i class="fa-solid fa-chevron-down text-[10px] transition-transform group-hover:rotate-180 opacity-70"></i>
                        </button>
                        <div class="absolute left-0 top-full hidden group-hover:block w-64 bg-white border border-slate-200 rounded-xl shadow-xl py-2 z-50 animate-fadeIn">
                            <a href="javascript:void(0)" onclick="openModal('modal-especialidades')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-user-doctor text-brand-600 w-4"></i> Especialidades
                            </a>
                            <a href="javascript:void(0)" onclick="openModal('modal-exames')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-microscope text-brand-600 w-4"></i> Exames
                            </a>
                            <a href="javascript:void(0)" onclick="openModal('modal-odontologia')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-tooth text-brand-600 w-4"></i> Odontologia
                            </a>
                            <a href="javascript:void(0)" onclick="openModal('modal-protocolos-ses')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-file-medical text-brand-600 w-4"></i> Protocolos SES
                            </a>
                        </div>
                    </div>

                    <!-- Submenu Dropdown: Alto Custo/TFD -->
                    <div class="relative group py-2">
                        <button class="flex items-center gap-1.5 hover:text-brand-600 transition-colors focus:outline-none">
                            <span>Alto Custo/TFD</span>
                            <i class="fa-solid fa-chevron-down text-[10px] transition-transform group-hover:rotate-180 opacity-70"></i>
                        </button>
                        <div class="absolute left-0 top-full hidden group-hover:block w-56 bg-white border border-slate-200 rounded-xl shadow-xl py-2 z-50 animate-fadeIn">
                            <a href="javascript:void(0)" onclick="openModal('modal-apac')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-file-prescription text-brand-600 w-4"></i> APAC
                            </a>
                            <a href="javascript:void(0)" onclick="openModal('modal-tfd')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-plane-departure text-brand-600 w-4"></i> TFD
                            </a>
                            <a href="javascript:void(0)" onclick="openModal('modal-saude-auditiva')" class="flex items-center gap-2.5 px-4 py-2.5 text-xs text-slate-700 hover:bg-slate-50 hover:text-brand-600 font-medium transition-colors">
                                <i class="fa-solid fa-ear-listen text-brand-600 w-4"></i> Saúde Auditiva
                            </a>
                        </div>
                    </div>

                    <a href="javascript:void(0)" onclick="openModal('modal-portarias-normativas')" class="text-navtext text-sm font-semibold hover:text-brand-600 transition-colors py-2">Portarias e Normativas</a>
                    <a href="#faq" class="hover:text-brand-600 transition-colors py-2">FAQ</a>
                </nav>

                <!-- Mobile Menu Hamburger Button -->
                <button id="mobile-menu-btn" class="lg:hidden text-slate-700 hover:text-slate-900 focus:outline-none p-2">
                    <i class="fa-solid fa-bars text-2xl"></i>
                </button>
            </div>
        </div>

        <div id="mobile-menu" class="hidden lg:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-5 space-y-2">
            <a href="#topo" class="block py-2 text-slate-700 font-medium hover:text-brand-600">Início</a>
            <a href="#noticias" class="block py-2 text-slate-700 font-medium hover:text-brand-600">Notícias</a>
            
            <!-- Mobile Accordion Dropdown -->
            <div>
                <button id="mobile-dropdown-btn" class="w-full flex items-center justify-between py-2 text-slate-700 font-medium hover:text-brand-600 focus:outline-none">
                    <span>Ofertas de Serviços e Protocolos de Acesso</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform" id="mobile-dropdown-icon"></i>
                </button>
                <div id="mobile-dropdown-menu" class="hidden pl-4 space-y-2 border-l-2 border-brand-600 my-1">
                    <a href="javascript:void(0)" onclick="openModal('modal-especialidades')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">Especialidades</a>
                    <a href="javascript:void(0)" onclick="openModal('modal-exames')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">Exames</a>
                    <a href="javascript:void(0)" onclick="openModal('modal-odontologia')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">Odontologia</a>
                    <a href="javascript:void(0)" onclick="openModal('modal-protocolos-ses')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">Protocolos SES</a>
                </div>
            </div>

            <!-- Mobile Accordion Dropdown: Alto Custo/TFD -->
            <div>
                <button id="mobile-dropdown-btn-2" class="w-full flex items-center justify-between py-2 text-slate-700 font-medium hover:text-brand-600 focus:outline-none">
                    <span>Alto Custo/TFD</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform" id="mobile-dropdown-icon-2"></i>
                </button>
                <div id="mobile-dropdown-menu-2" class="hidden pl-4 space-y-2 border-l-2 border-brand-600 my-1">
                    <a href="javascript:void(0)" onclick="openModal('modal-apac')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">APAC</a>
                    <a href="javascript:void(0)" onclick="openModal('modal-tfd')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">TFD</a>
                    <a href="javascript:void(0)" onclick="openModal('modal-saude-auditiva')" class="block py-1.5 text-xs text-slate-600 hover:text-brand-600 font-medium">Saúde Auditiva</a>
                </div>
            </div>

            <a href="javascript:void(0)" onclick="openModal('modal-portarias-normativas')" class="block py-2 text-slate-700 font-medium hover:text-brand-600">Portarias e Normativas</a>
            <a href="#faq" class="block py-2 text-slate-700 font-medium hover:text-brand-600">FAQ</a>
        </div>
    </header>

    <section id="inicio" class="bg-gradient-to-br from-brand-800 via-brand-700 to-brand-900 text-white py-16 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-5xl mx-auto text-center relative z-10">
            <span class="inline-block bg-brand-500/30 text-brand-100 border border-brand-400/30 text-xs font-semibold px-3 py-1 rounded-full mb-4">
                Portal Oficial de Regulação
            </span>
            <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight mb-4">
                Regulação em Saúde
            </h1>
            <p class="text-base sm:text-lg text-slate-200 max-w-2xl mx-auto mb-8 font-light">
                Acesse protocolos de encaminhamento, fluxos de acesso a exames, consultas especializadas e orientações para profissionais de saúde da SMS Florianópolis.
            </p>

            <!-- Search Input Bar -->
            <div class="max-w-2xl mx-auto relative">
                <div class="flex items-center bg-white rounded-xl shadow-lg overflow-hidden p-1.5 border border-slate-200">
                    <i class="fa-solid fa-magnifying-glass text-slate-400 text-lg ml-3 mr-2"></i>
                    <input type="text" id="search-input" oninput="filterItems()" onkeydown="if(event.key === 'Enter'){event.preventDefault();filterItems();}" placeholder="Busque por protocolo, exame, especialidade ou documento..." class="w-full py-2.5 px-2 text-slate-800 text-sm sm:text-base focus:outline-none">
                    <button type="button" onclick="filterItems()" class="bg-brand-600 hover:bg-brand-700 text-white px-5 py-2.5 rounded-lg font-medium text-sm transition-colors hidden sm:block">
                        Pesquisar
                    </button>
                </div>
                <!-- Resultados da busca global; ocultos enquanto o campo está vazio -->
                <div id="search-results" class="hidden mt-2 bg-white text-slate-800 rounded-xl border border-slate-200 shadow-xl max-h-80 overflow-y-auto text-left" role="region" aria-label="Resultados da pesquisa" aria-live="polite"></div>
            </div>

            <div class="mt-12 max-w-4xl mx-auto">
                <h3 class="text-xs font-bold text-brand-200 uppercase tracking-widest mb-4">Links Úteis</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <!-- Link 1: Lista Pública -->
                    <a href="https://florianopolis.celk.com.br/lista-publica?1" target="_blank" rel="noopener noreferrer" class="bg-white/10 hover:bg-white/20 border border-white/20 transition-all duration-200 rounded-xl p-5 flex flex-col items-center justify-center text-center group hover:-translate-y-1 shadow-sm">
                        <i class="fa-solid fa-users text-2xl mb-3 text-brand-300 group-hover:text-white transition-colors"></i>
                        <span class="text-sm font-bold text-white">Lista Pública</span>
                    </a>
                    
                    <!-- Link 2: Consultas SES -->
                    <a href="https://listadeespera.saude.sc.gov.br/#/home" target="_blank" rel="noopener noreferrer" class="bg-white/10 hover:bg-white/20 border border-white/20 transition-all duration-200 rounded-xl p-5 flex flex-col items-center justify-center text-center group hover:-translate-y-1 shadow-sm">
                        <i class="fa-solid fa-list-ul text-2xl mb-3 text-brand-300 group-hover:text-white transition-colors"></i>
                        <span class="text-sm font-bold text-white leading-tight">Lista de Espera<br>Consultas SES</span>
                    </a>
                    
                    <!-- Link 3: Cirurgias SES -->
                    <a href="https://listadeespera.saude.sc.gov.br/#/home" target="_blank" rel="noopener noreferrer" class="bg-white/10 hover:bg-white/20 border border-white/20 transition-all duration-200 rounded-xl p-5 flex flex-col items-center justify-center text-center group hover:-translate-y-1 shadow-sm">
                        <i class="fa-solid fa-notes-medical text-2xl mb-3 text-brand-300 group-hover:text-white transition-colors"></i>
                        <span class="text-sm font-bold text-white leading-tight">Lista de Espera<br>Cirurgias Eletivas SES</span>
                    </a>
                    
                    <!-- Link 4: Ouvidoria SES -->
                    <div class="bg-white/10 border border-white/20 rounded-xl p-5 flex flex-col items-center justify-center text-center shadow-sm">
                        <i class="fa-solid fa-headset text-2xl mb-2 text-brand-300"></i>
                        <span class="text-sm font-bold text-white mb-1.5">Ouvidoria SES</span>
                        <span class="text-xs text-brand-200 font-medium mb-1.5"><i class="fa-solid fa-phone text-[10px] mr-1"></i> 0800 048 2800</span>
                        <a href="mailto:ouvidoria@saude.sc.gov.br" class="text-[11px] tracking-tight text-brand-300 hover:text-white hover:underline whitespace-nowrap"><i class="fa-solid fa-envelope text-[10px] mr-1"></i> ouvidoria@saude.sc.gov.br</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="ofertas-servicos" class="py-12 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-10">
            <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Ofertas de Serviços e Protocolos de Acesso</h2>
            <p class="text-slate-600 text-sm mt-1">Selecione uma área abaixo para consultar as regras, critérios e encaminhamentos</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6" id="cards-container">
            
            <!-- Subitem 1: Especialidades -->
            <div id="especialidades" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-user-doctor"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">Especialidades</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Diretrizes para encaminhamento às especialidades médicas ambulatoriais do município e estado.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-especialidades')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Protocolos <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

            <!-- Subitem 2: Exames -->
            <div id="exames" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-microscope"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">Exames</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Instruções, critérios e formulários para regulação de exames de imagem, laboratoriais e alta complexidade.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-exames')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Protocolos de Exames <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

            <!-- Subitem 3: Odontologia -->
            <div id="odontologia" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-purple-100 text-purple-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-tooth"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">Odontologia</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Protocolos dos Centros de Especialidades Odontológicas (CEO) e encaminhamentos bucomaxilofaciais.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-odontologia')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Protocolos de Odontologia <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

            <!-- Subitem 4: Protocolos SES -->
            <div id="protocolos-ses" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-file-medical"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">Protocolos SES</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Diretrizes regulatórias e fluxos de acesso pactuados junto à Secretaria de Estado da Saúde (SES/SC).
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-protocolos-ses')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Protocolos SES <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

        </div>


        <!-- Modal Portarias e Normativas -->
        <div id="modal-portarias-normativas" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-4xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-portarias-normativas')" aria-label="Fechar Portarias e Normativas" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 rounded-full w-8 h-8 flex items-center justify-center z-10"><i class="fa-solid fa-xmark"></i></button>
                <div class="p-6 sm:p-10">
                    <div class="flex items-center gap-3 mb-6"><div class="w-12 h-12 bg-indigo-100 text-indigo-600 rounded-xl flex items-center justify-center text-xl"><i class="fa-solid fa-scale-balanced"></i></div><h3 class="text-xl sm:text-2xl font-bold text-slate-900 pr-8">Portarias e Normativas</h3></div>
                    <div class="space-y-3">
                    <div class="portaria-item border border-slate-200 rounded-xl p-4 sm:p-5 hover:border-indigo-300 transition-colors flex flex-col sm:flex-row sm:items-center gap-3 justify-between">
                        <h4 class="text-sm font-semibold text-slate-800 leading-relaxed flex-1">Política Nacional de Regulação (2008)</h4>
                        <a href="https://bvsms.saude.gov.br/bvs/saudelegis/gm/2008/prt1559_01_08_2008.html" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 rounded-lg px-4 py-2 text-xs font-bold transition-colors">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
                    </div>
                    <div class="portaria-item border border-slate-200 rounded-xl p-4 sm:p-5 hover:border-indigo-300 transition-colors flex flex-col sm:flex-row sm:items-center gap-3 justify-between">
                        <h4 class="text-sm font-semibold text-slate-800 leading-relaxed flex-1">Política Nacional de Regulação (2025)</h4>
                        <a href="https://www.in.gov.br/web/dou/-/portaria-gm/ms-n-9.262-de-30-de-dezembro-de-2025-678996477" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 rounded-lg px-4 py-2 text-xs font-bold transition-colors">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
                    </div>
                    <div class="portaria-item border border-slate-200 rounded-xl p-4 sm:p-5 hover:border-indigo-300 transition-colors flex flex-col sm:flex-row sm:items-center gap-3 justify-between">
                        <h4 class="text-sm font-semibold text-slate-800 leading-relaxed flex-1">INSTRUÇÃO NORMATIVA Nº 07/SMS/GAB/2019 - Estabelece diretrizes e procedimentos para instituir modelo de agenda para marcação de consultas, exames e procedimentos na atenção especializada no município de Florianópolis</h4>
                        <a href="https://drive.google.com/file/d/1O0gNKRkK0icZvBNEYGtv30zqxa4p3I7b/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 rounded-lg px-4 py-2 text-xs font-bold transition-colors">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
                    </div>
                    <div class="portaria-item border border-slate-200 rounded-xl p-4 sm:p-5 hover:border-indigo-300 transition-colors flex flex-col sm:flex-row sm:items-center gap-3 justify-between">
                        <h4 class="text-sm font-semibold text-slate-800 leading-relaxed flex-1">LEI Nº 17.066, DE 11 DE JANEIRO DE 2017 - Dispõe sobre a publicação, na internet, da lista de espera dos pacientes que aguardam por consultas (discriminadas por especialidade), exames e intervenções cirúrgicas e outros procedimentos nos estabelecimentos da rede pública de saúde do Estado de Santa Catarina.</h4>
                        <a href="https://leis.alesc.sc.gov.br/html/2017/17066_2017_Lei.html" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 rounded-lg px-4 py-2 text-xs font-bold transition-colors">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
                    </div>
                    <div class="portaria-item border border-slate-200 rounded-xl p-4 sm:p-5 hover:border-indigo-300 transition-colors flex flex-col sm:flex-row sm:items-center gap-3 justify-between">
                        <h4 class="text-sm font-semibold text-slate-800 leading-relaxed flex-1">Política Municipal de Regulação</h4>
                        <a href="https://drive.google.com/file/d/1u0rENdz03z25LONAwDJ7DNgifmy6bAkg/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 rounded-lg px-4 py-2 text-xs font-bold transition-colors">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
                    </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Modal Protocolos de Exames -->
        <div id="modal-exames" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
          <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
            <button onclick="closeModal('modal-exames')" aria-label="Fechar Exames" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 rounded-full w-8 h-8 flex items-center justify-center z-10"><i class="fa-solid fa-xmark"></i></button>
            <div class="p-6 sm:p-10">
              <div class="flex items-center gap-3 mb-5"><div class="w-10 h-10 bg-blue-100 text-blue-600 rounded-lg flex items-center justify-center text-xl"><i class="fa-solid fa-microscope"></i></div><h3 class="text-2xl font-bold text-slate-900">Protocolos de Exames</h3></div>
              <p class="text-sm text-slate-600 mb-4">Consulte os protocolos disponíveis e as agendas em construção.</p>
              <div class="relative mb-5"><i class="fa-solid fa-magnifying-glass absolute left-4 top-3.5 text-slate-400"></i><input id="search-modal-exames" type="text" oninput="filterModalExames()" placeholder="Buscar exame ou protocolo..." class="w-full border border-slate-200 rounded-lg pl-11 pr-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-blue-200"></div>
              <div class="space-y-3" id="exames-protocol-list"><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BACILOSCOPIA DIRETA P/ BAAR (HANSENIASE)</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE FÍGADO</h5><a href="https://drive.google.com/file/d/1c4ipYq8afZtXLOTXTFzi-RZIKq5aQb9e/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE GLÂNDULA SALIVAR POR PUNÇÃO GUIADA POR USG</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE LINFONODO POR PUNÇÃO GUIADA USG</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE MAMA GUIADA POR USG</h5><a href="https://drive.google.com/file/d/1NTx8iAMKj06ZvRuxkfEigUnll5LOyzKp/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE PRÓSTATA</h5><a href="https://drive.google.com/file/d/1HLKn2K5GTh8B3kzV74EvEtBaX5LrkiP_/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - BIÓPSIA DE TIREÓIDE</h5><a href="https://drive.google.com/file/d/1C1j-wSBpbC3xLQh2MJtZ-Z7W-JA_sdUw/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - CATETERISMO</h5><a href="https://drive.google.com/file/d/1mB-dyYSRrmAE5nBUvm-VPXCZyVue_da4/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - COLONOSCOPIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - COLPOSCOPIA</h5><a href="https://drive.google.com/file/d/1BCKwq0pOH8XuIZo6ZYBrbyOzjBAbovWB/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - DENSITOMETRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - DERMATOSCOPIA DIGITAL/TELEDERMATO</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ECOCARDIOGRAFIA TRANSESOFÁGICA</h5><a href="https://drive.google.com/file/d/1fWgkLLOB4SUnwyk9HHnwjF1TrfXm3zYH/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ECOCARDIOGRAFIA TRANSTORÁCICA ADULTO</h5><a href="https://drive.google.com/file/d/1w5sAAxF63AALMHB1XLEQydfcmEh6rQdG/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ECOCARDIOGRAFIA TRANSTORÁCICA PEDIATRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ELETROCARDIOGRAMA</h5><a href="https://drive.google.com/file/d/1XtIIvfMkJ0BYFNK_S7HvyxJee9gre_fK/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ELETROCARDIOGRAMA - PEDIATRIA</h5><a href="https://drive.google.com/file/d/1fgW_ZuafBCfnbbEQdpuo0IuF3JDa9L5s/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ELETROENCEFALOGRAFIA ADULTO</h5><a href="https://drive.google.com/file/d/15ze3j9xk4omFXqpCw1RLHGeohzo2LcnR/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ENDOSCOPIA DIGESTIVA ALTA</h5><a href="https://drive.google.com/file/d/15Wn93SkXSBZhOk2LW9BCBdC80zcxa87G/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ESPIROMETRIA</h5><a href="https://drive.google.com/file/d/1Si7Tw8rQEVuihDUnW9mNnfV-Leg24YZX/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - ANATOMOPATOLOGIA E CITOPATOLOGIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO ANGIOTOMOGRAFIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - CINTILOGRAFIA/MEDICINA NUCLEAR</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - DIAGNÓSTICO EM DOENÇAS RARAS</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SES- GRUPO - DIAGNOSTICO EM LABORATORIO CLINICO</h5><a href="https://drive.google.com/file/d/1ync77XnPO0heaj_qV16BjabfofQ1EKcv/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - DIAGNÓSTICO TROMBOFILIA EM GESTANTE</h5><a href="https://drive.google.com/file/d/1rYriu6UyUoIfy4KySwCGmpv5fcv2rLCw/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - EXAMES LABORATORIAIS</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - EXAMES LABORATORIAIS COM COLETA DOMICILIAR</h5><a href="https://drive.google.com/file/d/144qM3Ac63T_DVII-x6UqQw3wR8vVDIXV/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - EXAMES AUDIOLÓGICOS</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - LAB ACESSO RÁPIDO</h5><a href="https://drive.google.com/file/d/10lbTJ1nSTsJp-fva88OVSjLc-GZsGaop/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - DIAGNÓSTICO EM LABORATÓRIO CLÍNICO</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - RADIODIAGNÓSTICO ADULTO</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - RADIODIAGNÓSTICO PEDIATRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - RAIO X CONTRASTADO ADULTO</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4  gap-3"><h5 class="text-sm font-bold text-slate-800">SMS - GRUPO - RESSONÂNCIA MAGNÉTICA</h5><div class="mt-3 space-y-2"><div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-slate-50 border border-slate-200 rounded-lg p-3"><h6 class="text-xs font-semibold text-slate-700">RESSONÂNCIA MAGNÉTICA - JOELHO E COLUNA LOMBOSSACRA</h6><a href="https://drive.google.com/file/d/1EOBo1rfhYtYsVvGHOOAAskjnyGZmmnii/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-slate-50 border border-slate-200 rounded-lg p-3"><h6 class="text-xs font-semibold text-slate-700">RESSONÂNCIA MAGNÉTICA - CRÂNIO - ADULTO</h6><a href="https://drive.google.com/file/d/1PyNOVLikEhrWAucY9a9GUR-WOgdk-LNv/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div></div></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4  gap-3"><h5 class="text-sm font-bold text-slate-800">SMS - GRUPO - TOMOGRAFIA COMPUTADORIZADA</h5><div class="mt-3 space-y-2"><div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-slate-50 border border-slate-200 rounded-lg p-3"><h6 class="text-xs font-semibold text-slate-700">TOMOGRAFIA DE CRÂNIO - ADULTO</h6><a href="https://drive.google.com/file/d/1FmIR-ihEXVThsbSHAmFnMJBD75pvlo7O/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-slate-50 border border-slate-200 rounded-lg p-3"><h6 class="text-xs font-semibold text-slate-700">TOMOGRAFIA DE JOELHO E COLUNA LOMBOSSACRA</h6><a href="https://drive.google.com/file/d/1wOnB6Xa-r7VMIk9Yq0zgeinf2_3_cJ2w/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-slate-50 border border-slate-200 rounded-lg p-3"><h6 class="text-xs font-semibold text-slate-700">TOMOGRAFIA DE TÓRAX</h6><a href="https://drive.google.com/file/d/15hO5jGUywChJ9U82lcejPlM-HwPS71HD/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div></div></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - ULTRASSONOGRAFIA ADULTO</h5><a href="https://drive.google.com/file/d/1xeSGn75bdPJyG9HOFlqFmhMS0EkM8zUR/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - ULTRASSONOGRAFIA PEDIATRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - ULTRASSONOGRAFIA MAMARIA BILATERAL</h5><a href="https://drive.google.com/file/d/1RIRrkcJzDY_5mvMN8IOWeFDukMJubvb8/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - USG DOPPLER ADULTO</h5><a href="https://drive.google.com/file/d/1RdUhSNxgaNcYSSsQrccgWQYTtICN0UB2/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - GRUPO - USG DOPPLER PEDIATRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - HOLTER 24 HORAS</h5><a href="https://drive.google.com/file/d/1L2t1XILpFgclu235O0-twya4vUs_Budv/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - HOLTER 24 HORAS - PEDIATRIA</h5><a href="https://drive.google.com/file/d/1bfQ0lGz1TTTW2uiafCjURf7DvgJztlcc/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - IMUNOHISTOQUIMICA DE NEOPLASIAS MALIGNAS</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - MAMOGRAFIA BILATERAL PARA RASTREAMENTO</h5><a href="https://drive.google.com/file/d/1ryxrfoy_EM9I4iwbAx3Fqixmqxc97U4z/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - MAMOGRAFIA COM COMPRESSÃO/MAGNIFICAÇÃO</h5><a href="https://drive.google.com/file/d/1zs8Mt1aRBR6CrY3NxtS8GljRnYMZ8yqD/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - MAMOGRAFIA DIAGNÓSTICA</h5><a href="https://drive.google.com/file/d/1_UHJ-Z3ca_VNmvgjc8rNkT55LHkl-aEG/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - MONITORIZAÇÃO DA PRESSÃO ARTERIAL - MAPA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - MONITORIZAÇÃO DA PRESSÃO ARTERIAL - MAPA - PEDIATRIA</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - PPD / TESTE IGRA</h5><a href="https://drive.google.com/file/d/1GomNW1gYeRu8YpJPqW2j9WMULVDdN2k3/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - TESTE ERGOMÉTRICO</h5><a href="https://drive.google.com/file/d/1GecZgTmUuUYvT0QpH_Ce6X4Lmap8ltS2/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - TESTE ERGOMÉTRICO PEDIATRIA</h5><a href="https://drive.google.com/file/d/1GecZgTmUuUYvT0QpH_Ce6X4Lmap8ltS2/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - TESTE DE PROCESSAMENTO AUDITIVO</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ULTRASSONOGRAFIA OBSTÉTRICA (SISPRENATAL)</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ULTRASSONOGRAFIA OBSTÉTRICA TRANSVAGINAL</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - USG OBSTÉTRICA COM DOPPLER</h5><a href="https://drive.google.com/file/d/1K9OCEpvoZJ6m7l6Lt7w8477kF59TQFLd/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - ULTRASSONOGRAFIA DE PROSTATA (TRANSRETAL)</h5><span class="text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">Em construção</span></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - APAC - VASECTOMIA</h5><a href="https://drive.google.com/file/d/1uFw-DdcOS5i105XoopZzWtSKtXQZtmR3/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - VIDEONASOLARINGOSCOPIA ADULTO</h5><a href="https://drive.google.com/file/d/1oQOFA-LUmZEiBFPtEVomgt4S0RySd6sy/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div><div class="exames-protocol-item bg-white border border-slate-200 hover:border-blue-300 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3"><h5 class="text-sm font-semibold text-slate-800 flex-1">SMS - VIDEONASOLARINGOSCOPIA PEDIATRIA</h5><a href="https://drive.google.com/file/d/1II3eR1_zlDOIOlIFD0g2r37Z86AtxaCY/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1 bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-700 px-3 py-2 rounded-lg text-xs font-semibold">Acessar <i class="fa-solid fa-arrow-up-right-from-square"></i></a></div></div>
            </div>
          </div>
        </div>

        <!-- Modal Protocolos SES: mantém a identidade visual do portal -->
        <div id="modal-protocolos-ses" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-protocolos-ses')" aria-label="Fechar Protocolos SES" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10"><i class="fa-solid fa-xmark"></i></button>
                <div class="p-6 sm:p-10">
                    <div class="flex items-center space-x-3 mb-6">
                        <div class="w-10 h-10 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center text-xl"><i class="fa-solid fa-file-medical"></i></div>
                        <h3 class="text-2xl font-bold text-slate-900">Protocolos SES</h3>
                    </div>
                    <div class="bg-amber-50 border border-amber-200 rounded-xl p-5 mb-7">
                        <h4 class="text-sm font-bold text-slate-900 mb-2">Protocolos de Acesso e Classificação de Risco — SES/SC</h4>
                        <p class="text-sm text-slate-600 mb-4">Consulte os protocolos publicados pela Secretaria de Estado da Saúde de Santa Catarina.</p>
                        <a href="https://www.saude.sc.gov.br/index.php/pt/regulacao/protocolo-de-acesso-e-classificacao-de-risco" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-amber-100 hover:bg-amber-200 text-amber-800 border border-amber-300 rounded-lg px-4 py-2.5 text-xs font-semibold transition-colors"><i class="fa-solid fa-arrow-up-right-from-square"></i> Acessar Protocolos SES</a>
                    </div>
                    <h4 class="text-lg font-bold text-slate-900 mb-4">Agendas de Matriciamento SES</h4>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-5 mb-6">
                        <div class="bg-white border border-slate-200 rounded-xl p-5">
                            <h5 class="text-base font-bold text-amber-700 mb-3">Matriciamento Compulsório</h5>
                            <p class="text-sm text-slate-700 leading-relaxed mb-3"><strong>a) Para todo Estado:</strong> Hematologia Adulto.</p>
                            <p class="text-sm text-slate-700 leading-relaxed"><strong>b) Somente para acesso aos prestadores da Grande Fpolis:</strong> Pediatria – Programa Saúde na Escola e Neurologia Adulto.</p>
                        </div>
                        <div class="bg-white border border-slate-200 rounded-xl p-5">
                            <h5 class="text-base font-bold text-amber-700 mb-3">Matriciamento Consultivo</h5>
                            <p class="text-sm text-slate-700 leading-relaxed mb-3"><strong>a) Para todo Estado:</strong> Ortopedia Adulto, Pneumologia Adulto e Pediatria, Tuberculose, Hanseníase, Hepatite B e C, HIV, Sífilis, Reumatologia Adulto, Infectologia Pediatria, Cirurgia Geral – Pediatria, Endocrinologia Adulto e Ortopedia Pediatria.</p>
                            <p class="text-sm text-slate-700 leading-relaxed"><strong>b) Somente para acesso aos prestadores da Grande Fpolis:</strong> Gestante Alto Risco.</p>
                        </div>
                    </div>
                    <div class="bg-slate-50 border border-slate-200 rounded-xl p-5">
                        <h5 class="text-sm font-bold text-slate-900 mb-2">Contato GERAM</h5>
                        <div class="flex flex-wrap gap-x-6 gap-y-2 text-sm text-slate-700">
                            <a href="tel:+554836647306" class="hover:text-amber-700"><i class="fa-solid fa-phone mr-2 text-amber-600"></i>(48) 3664-7306</a>
                            <a href="mailto:geram@saude.sc.gov.br" class="hover:text-amber-700"><i class="fa-solid fa-envelope mr-2 text-amber-600"></i>geram@saude.sc.gov.br</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Protocolos de Odontologia: mesma estrutura visual de Especialidades -->
        <div id="modal-odontologia" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-odontologia')" aria-label="Fechar protocolos de odontologia" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10"><i class="fa-solid fa-xmark"></i></button>
                <div class="p-6 sm:p-10">
                    <div class="flex items-center space-x-3 mb-6">
                        <div class="w-10 h-10 bg-purple-100 text-purple-600 rounded-lg flex items-center justify-center text-xl"><i class="fa-solid fa-tooth"></i></div>
                        <h3 class="text-2xl font-bold text-slate-900">Protocolos de Odontologia</h3>
                    </div>
                    <p class="text-slate-700 text-sm leading-relaxed mb-6">Selecione um protocolo para acessar o documento no Google Drive.</p>
                    <div class="mb-6 relative"><div class="flex items-center bg-slate-50 rounded-xl overflow-hidden p-1.5 border border-slate-200 shadow-inner">
                        <i class="fa-solid fa-magnifying-glass text-slate-400 text-sm ml-3 mr-2"></i>
                        <input type="text" id="search-modal-odontologia" onkeyup="filterModalOdontologia()" placeholder="Filtrar protocolos de odontologia..." class="w-full py-2 px-2 bg-transparent text-slate-800 text-sm focus:outline-none placeholder:text-slate-400">
                    </div></div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4" id="modal-odontologia-grid">
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM BUCOMAXILOFACIAL</h5>
                            <a href="https://drive.google.com/file/d/1Aw0iPXsP7Bm5KtZcHjCU12PQFNk3GkJ1/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ENDODONTIA</h5>
                            <a href="https://drive.google.com/file/d/1v6ddJvqOXpTydCWbf2LTMs28nJCPhsal/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ENDODONTIA DE DECÍDUOS</h5>
                            <a href="https://drive.google.com/file/d/18jglt_Qi1Rli2qXYwr2U7LDoTdKSfEpz/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - ESTOMATOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1S8b5k7yuU7atr0p7EpAOA3HvOpIbhwjZ/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - FRENECTOMIA/FRENOTOMIA</h5>
                            <a href="https://drive.google.com/file/d/16CyBH-s-3o6rZGADwAbVWeBQwCifqVCo/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - ODONTOPEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/12cqx8n1iJSpRoP5ltWb5otzN-duXB8np/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - PERIODONTIA</h5>
                            <a href="https://drive.google.com/file/d/1qVQIuT-iX0RmdwiTs7Buo78dRknj5eBe/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA ODONTO PCTE NECESSIDADES ESPECIAIS</h5>
                            <a href="https://drive.google.com/file/d/1slO6ZD-qVzmSywm9wJORG80k7GXXNBpT/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CIRURGIA ODONTO - PCTE COM NECESSIDADES ESPECIAIS</h5>
                            <a href="https://drive.google.com/file/d/1eYrAld0F2kgAPYDrXr5wgRajO7X1bs8o/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PRÓTESE DENTÁRIA TOTAL</h5>
                            <a href="https://drive.google.com/file/d/1EZsAlRYFKwvcwnQlrZKmcZm1M21bdZl9/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - GRUPO - RADIOLOGIA ODONTOLÓGICA</h5>
                            <a href="https://drive.google.com/file/d/18mY8OjPMLGWzAwtSHbm7OgjWueEhbGL8/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">RESSONANCIA MAGNETICA DE FACE / ATM – ODONTOLOGICA</h5>
                            <a href="https://drive.google.com/file/d/14OSgOw89-JXth2mEOyPbGKZPZDVkHDeJ/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                        <div class="odontologia-protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-purple-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">TOMOGRAFIA DE FACE / SEIOS DA FACE / ATM - ODONTOLOGICA</h5>
                            <a href="https://drive.google.com/file/d/1PdphIsJr6oi9Uh0psFSyEihi8JmeWKFc/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-purple-50 hover:bg-purple-100 text-purple-600 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-purple-200"><i class="fa-brands fa-google-drive text-sm"></i> Acessar</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Detalhamento Especialidades (Modal) -->
        <div id="modal-especialidades" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-especialidades')" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <div class="p-6 sm:p-10">
                    <div class="flex items-center space-x-3 mb-6">
                        <div class="w-10 h-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center text-xl">
                            <i class="fa-solid fa-user-doctor"></i>
                        </div>
                        <h3 class="text-2xl font-bold text-slate-900">Protocolos de Especialidades</h3>
                    </div>
                    
                    <p class="text-slate-700 text-sm leading-relaxed mb-6">
                        Abaixo estão disponíveis os protocolos e diretrizes de encaminhamento para as especialidades médicas ambulatoriais. 
                        Clique no botão de cada especialidade para abrir o documento oficial no Google Drive.
                    </p>

                    <!-- Barra de Pesquisa da Modal -->
                    <div class="mb-6 relative">
                        <div class="flex items-center bg-slate-50 rounded-xl overflow-hidden p-1.5 border border-slate-200 shadow-inner">
                            <i class="fa-solid fa-magnifying-glass text-slate-400 text-sm ml-3 mr-2"></i>
                            <input type="text" id="search-modal-protocolos" onkeyup="filterModalProtocolos()" placeholder="Filtrar por nome do protocolo ou especialidade..." class="w-full py-2 px-2 bg-transparent text-slate-800 text-sm focus:outline-none placeholder:text-slate-400">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4" id="modal-protocolos-grid">
                        
                        <!-- Acupuntura -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ACUPUNTURA</h5>
                            <a href="https://drive.google.com/file/d/1_JxPeFlFR9qOC-Um5LUYvA89FMcIHB4A/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Cardiologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM CARDIOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/10oAYh9KauTzKBt30qVs1vHPgCfKlfegW/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Cardiologia Pré-Angioplastia (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM CARDIOLOGIA PRÉ- ANGIOPLASTIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Cirurgia Cardíaca (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM CIRURGIA CARDÍACA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Cirurgia Geral -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM CIRURGIA GERAL</h5>
                            <a href="https://drive.google.com/file/d/1a2dhLCbNByOBPzYu8XnAE86UksGanXFY/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Cirurgia Vascular (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM CIRURGIA VASCULAR</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Dermatologia Adulto (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM DERMATOLOGIA ADULTO</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Dermatologia Pediatria (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM DERMATOLOGIA PEDIATRIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Endocrinologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ENDOCRINOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1RLjtaEg-UnPjWwYPoU2cPV7W3YfNVMj5/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Endocrinologia Diabetes -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ENDOCRINOLOGIA DIABETES</h5>
                            <a href="https://drive.google.com/file/d/1RLjtaEg-UnPjWwYPoU2cPV7W3YfNVMj5/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Fisioterapia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM FISIOTERAPIA</h5>
                            <a href="https://drive.google.com/file/d/1BO3ZmcLgCuSwq8luHnj2EuskFKqw8WdX/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Fisioterapia - APS -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM FISIOTERAPIA - APS</h5>
                            <a href="https://drive.google.com/file/d/1JoJBAJR0stt9Ehxf7hlxuGtVR6Jay112/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Fonoaudiologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM FONOAUDIOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1sOJM_SRBmDbrIs4yqWreOKSZPRu3rvoH/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Fonoaudiologia Pediatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM FONOAUDIOLOGIA PEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1qedj-O7V8qL8rtiVItlUfxpiPKAC_8AV/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Gastroenterologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM GASTROENTEROLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/12tN53baowd_tDGCL0p5yI1c1t2cMqshv/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Gastroenterologia Pediatria (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM GASTROENTEROLOGIA PEDIATRIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Geriatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM GERIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1pmNr9Sc78Uxiv9hBtOQqHuOp4Vw_RHZ_/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Teleconsulta - Geriatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - TELECONSULTA - GERIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1pmNr9Sc78Uxiv9hBtOQqHuOp4Vw_RHZ_/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ginecologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM GINECOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/16dfRh2qce4OfBm9GxDFtpEcezZ7euJqB/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ginecologia - DIU -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM GINECOLOGIA - DIU</h5>
                            <a href="https://drive.google.com/file/d/1mquZfQH-PjYvZSqBPUsuMj5A5EaCFiHw/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ginecologia - Alto Risco -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM GINECOLOGIA - ALTO RISCO</h5>
                            <a href="https://drive.google.com/file/d/1DbTamN4OAKO3Uj1qZTfboW2gDXAiI0zw/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Hematologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM HEMATOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1M4OuM8OycX9kFcO7Iq3HAaEwwNfpqgl5/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Hepatologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM HEPATOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1vmWArTvgRl-nYLy75aKFDDRdyKqMYm5s/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Homeopatia (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM HOMEOPATIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Teleconsulta - Homeopatia (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - TELECONSULTA - HOMEOPATIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Infectologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM INFECTOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1PBTc4fbu7ChbqTK4YudNvHDCo18_cc9b/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Mastologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM MASTOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/154zm_xwoU2eUCLXlPJ5z6ErXMy8AigRd/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Neurologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM NEUROLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1gwo2mYfDu8mQDrqjN__m1kPMSM89bcHJ/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Teleconsulta - Neurologia Pediatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - TELECONSULTA - NEUROLOGIA PEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1jzwzn9RXXLTZvcBLO8LeOZBiYkpVTfgy/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Nutrição Especializada -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM NUTRIÇÃO ESPECIALIZADA</h5>
                            <a href="https://drive.google.com/file/d/14lL6K7vV42QwUur4T5yxoejW3nDA-RoV/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Nutrologia Infantil -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM NUTROLOGIA INFANTIL</h5>
                            <a href="https://drive.google.com/file/d/1GLVszWFkg2R5y1n8bDs8H7Bs84Nnxb4n/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Teleconsulta - Nutrologia Infantil -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - TELECONSULTA - NUTROLOGIA INFANTIL</h5>
                            <a href="https://drive.google.com/file/d/1gg3CVpVL140PqHymMeCDRnUYk_d4cLqx/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Oftalmologia - Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM OFTALMOLOGIA - ADULTO</h5>
                            <a href="https://drive.google.com/file/d/18t_9tUuqRju3EChoBqJPUOf_SC8Drgu0/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Oftalmologia - Pediatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM OFTALMOLOGIA - PEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1_nef4gG_ZWU1F8RCNytyBoGp8eqRGzSC/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ortopedia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM ORTOPEDIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1NW9EaLe5ayzX_NzVT--zRqQXDfLc3zoB/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Otorrinolaringologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM OTORRINOLARINGOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1BIUpisVe_LvjmtcPIoklnzhSRZQyOyko/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Otorrinolaringologia Pediatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM OTORRINOLARINGOLOGIA PEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1SNr_kV0KDMeNiKA2c-vYjAFYWJgoFjgb/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Pediatria -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PEDIATRIA</h5>
                            <a href="https://drive.google.com/file/d/1zeTdth7Z0mM1lnjJ9u-EkLH-CjfryBEl/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Pequenas Cirurgias -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PEQUENAS CIRURGIAS</h5>
                            <a href="https://drive.google.com/file/d/1v6r5YY5WXqr-E3eKZR0PL1J56Z4Sefbr/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Pequenas Cirurgias - Face (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM PEQUENAS CIRURGIAS - FACE</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Pneumologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PNEUMOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1NbnXqyjzLE2Zmvcs_aVlKHSTVAXkYWQY/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Psicologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PSICOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/172YiyAHKlhR41wpQKijlEmGYrqrLuNXr/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Psicologia Amb Infantil - Sessão -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PSICOLOGIA AMB INFANTIL - SESSÃO</h5>
                            <a href="https://drive.google.com/file/d/1MFiqHKfhMJ4RTEgo53PbCCW7IzWujhan/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Psiquiatria Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PSIQUIATRIA ADULTO (A PARTIR DE 15 ANOS)</h5>
                            <a href="https://drive.google.com/file/d/1amEtD2qOzu7cdqQD2GHgsG4vrLdBPY7L/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Psiquiatria Infantil (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CONSULTA EM PSIQUIATRIA INFANTIL</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Teleconsulta em Psiquiatria (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - TELECONSULTA EM PSIQUIATRIA</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>

                        <!-- Ambulatório 1º Episódio Psicótico -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA AMBULATÓRIO 1º EPISÓDIO PSICÓTICO</h5>
                            <a href="https://drive.google.com/file/d/1Sibbk3ALgvlpNzk02ALabWi-atOckLjX/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ambulatório de Transtornos Aditivos -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA AMBULATÓRIO DE TRANSTORNOS ADITIVOS</h5>
                            <a href="https://drive.google.com/file/d/1uqwBeEOaaPbUQhXz1y77CzWA8RsjbpxT/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Saúde Mental Infância e Adolescência -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - SAÚDE MENTAL INFÂNCIA E ADOLESCÊNCIA</h5>
                            <a href="https://drive.google.com/file/d/1wDHgyTVlhshA_DRBbLjj6bWqROl2Nb9x/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- CeDRA - Consulta em Psiquiatria Infantil (Em Construção) -->
                        <div class="protocol-item bg-slate-50 border border-slate-200 p-4 rounded-xl flex flex-col justify-between opacity-70">
                            <h5 class="text-[11px] font-bold text-slate-500 mb-3 leading-snug uppercase">SMS - CeDRA - CONSULTA EM PSIQUIATRIA INFANTIL</h5>
                            <button disabled class="inline-flex items-center justify-center w-full gap-1.5 bg-slate-100 text-slate-400 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider border border-slate-200 cursor-not-allowed">
                                <i class="fa-solid fa-person-digging text-sm"></i> Em Construção
                            </button>
                        </div>


                        <!-- Triagem CeDRA -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - TRIAGEM CeDRA</h5>
                            <a href="https://drive.google.com/file/d/1LYsP7xUyQKJJRyh9u8diDYnRG97OVZ8x/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Proctologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM PROCTOLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1hhjsPPsAiBjWw0gp3SCRMVdVW3xiEkGT/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Reumatologia Adulto -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM REUMATOLOGIA ADULTO</h5>
                            <a href="https://drive.google.com/file/d/1hoHrYs3BfwSusOKvlOextwbUX0leejRW/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Ambulatório Trans -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - AMBULATÓRIO TRANS</h5>
                            <a href="https://drive.google.com/file/d/1zkVopV-xYyuJOkzDQ1bkxgGWY9P5AE9P/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Protocolo de acesso RNM e TC de crânio - crianças e adolescentes -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">PROTOCOLO DE ACESSO - RNM E TC DE CRÂNIO (CRIANÇAS E ADOLESCENTES)</h5>
                            <a href="https://drive.google.com/file/d/1_guD1t1IkHv9nP_rB736ng-F1UqBOGGA/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                        <!-- Urologia -->
                        <div class="protocol-item bg-white border border-slate-200 p-4 rounded-xl flex flex-col justify-between hover:border-emerald-300 hover:shadow-md transition-all">
                            <h5 class="text-[11px] font-bold text-slate-800 mb-3 leading-snug uppercase">SMS - CONSULTA EM UROLOGIA</h5>
                            <a href="https://drive.google.com/file/d/1CcKIWtqo7QuusU7RoZgRRazz1EPvy9Rh/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-semibold px-3 py-2.5 rounded-lg text-[10px] uppercase tracking-wider transition-colors border border-emerald-200">
                                <i class="fa-brands fa-google-drive text-sm"></i> Acessar
                            </a>
                        </div>

                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="noticias" class="bg-slate-100 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-center justify-between mb-8">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Notícias e Comunicados</h2>
                    <p class="text-slate-600 text-sm mt-1">Fique informado sobre atualizações de fluxos, avisos e notas técnicas</p>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Espaço reservado para futuras notícias e comunicados -->
                <div class="md:col-span-3 bg-white rounded-xl border border-slate-200 p-6 shadow-sm text-center">
                    <p class="text-slate-600 text-sm">Nenhuma notícia ou comunicado no momento.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="alto-custo" class="py-12 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="bg-gradient-to-r from-brand-900 to-brand-800 text-white rounded-2xl p-8 sm:p-10 shadow-lg relative overflow-hidden mb-8">
            <div class="max-w-3xl relative z-10">
                <span class="text-xs font-bold uppercase tracking-wider text-amber-400 bg-amber-400/10 border border-amber-400/20 px-3 py-1 rounded-full">Tratamento Fora do Domicílio & Medicamentos</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold mt-3 mb-4">Alto Custo / TFD</h2>
                <p class="text-slate-200 text-sm leading-relaxed mb-6 font-light">
                    Acesse orientações, formulários de solicitação de medicamentos de alto custo, laudos LME e procedimentos para requerimento do Tratamento Fora do Domicílio (TFD) e Saúde Auditiva.
                </p>
                <div class="flex flex-wrap gap-3">
                    <a href="#downloads" class="bg-amber-400 hover:bg-amber-500 text-slate-900 font-bold text-xs px-5 py-2.5 rounded-lg transition-colors inline-flex items-center">
                        <i class="fa-solid fa-file-pdf mr-2"></i> Baixar Formulários de LME/TFD
                    </a>
                </div>
            </div>
        </div>

        <!-- Subitens de Alto Custo / TFD -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <!-- Subitem 1: APAC -->
            <div id="apac" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-file-prescription"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">APAC</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Autorização de Procedimentos Ambulatoriais. Laudos de LME, medicamentos de alto custo e procedimentos de alta complexidade.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-apac')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Detalhes sobre APAC <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

            <!-- Subitem 2: TFD -->
            <div id="tfd" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-indigo-100 text-indigo-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-plane-departure"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">TFD</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Tratamento Fora do Domicílio. Regras, documentação necessária e formulários para deslocamentos interestaduais ou intermunicipais.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-tfd')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Detalhes sobre TFD <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>

            <!-- Subitem 3: Saúde Auditiva -->
            <div id="saude-auditiva" class="item-card bg-white border border-slate-200 rounded-xl p-6 hover:shadow-lg transition-all hover:-translate-y-1 flex flex-col justify-between">
                <div>
                    <div class="w-12 h-12 bg-teal-100 text-teal-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-ear-listen"></i>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2">Saúde Auditiva</h3>
                    <p class="text-slate-600 text-xs leading-relaxed mb-4">
                        Fluxos para concessão de aparelhos auditivos (AASI), exames audiológicos e reabilitação na rede de saúde.
                    </p>
                </div>
                <a href="javascript:void(0)" onclick="openModal('modal-saude-auditiva')" class="text-brand-600 font-semibold text-xs inline-flex items-center hover:underline">
                    Ver Diretrizes de Saúde Auditiva <i class="fa-solid fa-arrow-right ml-1.5"></i>
                </a>
            </div>
        </div>

        <!-- Detalhamento APAC (Agora como Modal) -->
        <div id="modal-apac" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-apac')" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <div class="p-6 sm:p-10">
            <div class="flex items-center space-x-3 mb-6">
                <div class="w-10 h-10 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center text-xl">
                    <i class="fa-solid fa-file-prescription"></i>
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Autorizações de APAC</h3>
            </div>

            <p class="text-slate-700 text-sm leading-relaxed mb-6">
                A <strong>Autorização de Procedimentos de Alto Custo (APAC)</strong> é um documento emitido por hospitais ou prestadores para procedimentos de alta complexidade, como exames oftalmológicos e postectomia.
            </p>

            <div class="bg-red-50 border-l-4 border-red-500 p-4 mb-8 rounded-r-lg">
                <div class="flex items-start">
                    <i class="fa-solid fa-triangle-exclamation text-red-500 text-lg mt-0.5 mr-3"></i>
                    <p class="text-sm text-red-900 font-medium leading-relaxed">
                        <strong>ATENÇÃO:</strong> Os Centros de Saúde <strong>não devem</strong> inserir APACs no SISREG. Quando isso ocorre, o agendamento do procedimento pode ser feito sem a emissão da autorização pela Gerência de Regulação, impedindo o paciente de realizá-lo no hospital.
                    </p>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
                <!-- Col 1 -->
                <div>
                    <h4 class="text-base font-bold text-slate-900 mb-4 flex items-center"><i class="fa-solid fa-clipboard-list text-brand-600 mr-2"></i> Como proceder quando o paciente chega com uma APAC</h4>
                    <p class="text-sm text-slate-700 mb-4">Ao receber um paciente portando uma APAC, a equipe do Centro de Saúde deve orientá-lo a encaminhar o documento para a <strong>Gerência de Regulação – Setor de Alto Custo</strong>:</p>
                    <ul class="space-y-4 text-sm text-slate-700 bg-slate-50 p-4 rounded-xl border border-slate-100">
                        <li class="flex items-start">
                            <i class="fa-brands fa-whatsapp text-green-500 mt-1 mr-3 text-xl"></i> 
                            <div>
                                <strong>WhatsApp:</strong> (48) 98856-2156<br>
                                <span class="text-xs text-slate-500 mt-1 block"><strong>Prazo de resposta:</strong> até 3 dias úteis. Para evitar atrasos, oriente o paciente a não enviar mensagens adicionais antes do retorno da equipe.</span>
                            </div>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-location-dot text-brand-600 mt-1 mr-3 text-xl"></i> 
                            <div>
                                <strong>Presencialmente:</strong><br>
                                Secretaria Municipal de Saúde de Florianópolis<br>
                                Av. Prof. Henrique da Silva Fontes, 6100 – Trindade, Florianópolis – SC, 88036-700 – Alto Custo<br>
                                Segunda a sexta-feira, das 8h às 14h
                            </div>
                        </li>
                    </ul>
                </div>

                <!-- Col 2 -->
                <div class="space-y-8">
                    <div>
                        <h4 class="text-base font-bold text-slate-900 mb-3 flex items-center"><i class="fa-solid fa-list-check text-brand-600 mr-2"></i> Etapas realizadas pela Gerência de Regulação</h4>
                        <ol class="list-decimal list-inside space-y-2 text-sm text-slate-700">
                            <li>Insere o paciente no SISREG e acompanha o andamento da solicitação até o agendamento.</li>
                            <li>Registra a demanda no Sistema de Controle de Alto Custo.</li>
                            <li>Emite a autorização de APAC assinada pelo médico regulador responsável.</li>
                        </ol>
                    </div>

                    <div>
                        <h4 class="text-base font-bold text-slate-900 mb-3 flex items-center"><i class="fa-regular fa-folder-open text-brand-600 mr-2"></i> Documentos obrigatórios no dia do procedimento</h4>
                        <p class="text-sm text-slate-700 mb-2">O paciente deve apresentar no hospital:</p>
                        <ul class="list-disc list-inside space-y-1 text-sm text-slate-700">
                            <li>Pedido de APAC;</li>
                            <li>Autorização de APAC assinada pelo médico regulador (emitida pela Gerência de Regulação);</li>
                            <li>Autorização de agendamento no SISREG.</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="mb-8">
                <h4 class="text-base font-bold text-slate-900 mb-4 flex items-center"><i class="fa-solid fa-notes-medical text-brand-600 mr-2"></i> Procedimentos que necessitam de APAC e Autorização AC</h4>
                
                <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 mb-4 flex items-start">
                    <i class="fa-solid fa-circle-info text-brand-500 mt-0.5 mr-2 text-sm"></i>
                    <p class="text-xs text-slate-700 leading-relaxed">
                        <strong>Observação:</strong> Para os procedimentos oftalmológicos, as siglas OD, OE e AO correspondem, respectivamente, a olho direito, olho esquerdo e ambos os olhos, conforme a nomenclatura utilizada no sistema.
                    </p>
                </div>

                <div class="columns-1 md:columns-2 lg:columns-3 gap-4 text-xs">
                    <!-- Grupo: Facoemulsificação -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Facoemulsificação</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Facoemulsificação</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Facoemulsificação c/ implante de lente intra-ocular dobrável</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Facoemulsificação c/ implante de lente intra-ocular dobrável – OD</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Facoemulsificação c/ implante de lente intra-ocular dobrável – OE</li>
                        </ul>
                    </div>

                    <!-- Grupo: Pan-Foto / Foto -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Pan-Foto / Foto</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Fotocoagulação a laser – AO</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Fotocoagulação a laser – AO PFC</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Fotocoagulação a laser – OD</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Fotocoagulação a laser – OE</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação de retina a laser – AO</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação de retina a laser – OD</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação de retina a laser – OE</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação a laser – AO</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação a laser – OD</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Pan-fotocoagulação a laser – OE</li>
                        </ul>
                    </div>

                    <!-- Grupo: Capsulotomia / YAG -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Capsulotomia / YAG</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Capsulotomia a YAG laser</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Capsulotomia a YAG laser – AO</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Capsulotomia a YAG laser – OD</li>
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Capsulotomia a YAG laser – OE</li>
                        </ul>
                    </div>

                    <!-- Grupo: TT Medicamentoso -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">TT Medicamentoso</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Tratamento medicamentoso de retina</li>
                        </ul>
                    </div>

                    <!-- Grupo: OCT -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">OCT</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Tomografia de coerência óptica</li>
                        </ul>
                    </div>

                    <!-- Grupo: Postectomia -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Postectomia</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Postectomia</li>
                        </ul>
                    </div>

                    <!-- Grupo: Vasectomia -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Vasectomia</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Vasectomia</li>
                        </ul>
                    </div>

                    <!-- Grupo: Calázio -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Calázio</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Calázio</li>
                        </ul>
                    </div>

                    <!-- Grupo: Iridotomia -->
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm mb-4 break-inside-avoid">
                        <h5 class="font-bold text-slate-800 uppercase tracking-wider mb-3 border-b border-slate-100 pb-2">Iridotomia</h5>
                        <ul class="space-y-2 text-slate-700">
                            <li class="flex items-start"><i class="fa-solid fa-check text-emerald-500 mr-2 mt-0.5"></i> Iridotomia</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="bg-brand-50 border border-brand-200 p-5 rounded-xl relative overflow-hidden">
                <div class="absolute top-0 right-0 w-32 h-32 bg-brand-500/10 rounded-full -mr-10 -mt-10 blur-xl"></div>
                <h4 class="text-base font-bold text-brand-900 mb-3 flex items-center relative z-10"><i class="fa-solid fa-hospital text-brand-600 mr-2"></i> Casos Específicos – APAC emitida pelo HU</h4>
                <p class="text-sm text-slate-700 mb-4 relative z-10">
                    O Hospital Universitário (HU) tem emitido APACs de procedimentos oftalmológicos que não realiza. Nestes casos, o Centro de Saúde deve inserir a solicitação no sistema CELK em:
                </p>
                <div class="bg-white border-l-4 border-brand-500 shadow-sm p-3 rounded-lg text-sm text-slate-800 font-bold mb-4 inline-block relative z-10">
                    SMS – CONSULTA EM OFTALMOLOGIA ADULTO/ PEDIATRIA
                </div>
                <ul class="list-disc list-inside space-y-1.5 text-sm text-slate-700 mb-4 relative z-10">
                    <li>Incluir dados clínicos relevantes da APAC;</li>
                    <li>Informar que o paciente vem do HU e que houve solicitação do procedimento e/ou exame específico pelo médico oftalmologista.</li>
                </ul>
                <p class="text-xs text-slate-500 italic relative z-10 bg-white/60 p-2 rounded">
                    <i class="fa-solid fa-circle-info mr-1 text-brand-500"></i> Essas informações auxiliam o médico regulador na correta classificação do paciente na fila e no encaminhamento para o MultiHospital.
                </p>
            </div>
        </div>
        </div>
        </div>

        <!-- Detalhamento TFD (Agora como Modal) -->
        <div id="modal-tfd" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
            <div class="bg-white w-full max-w-5xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
                <button onclick="closeModal('modal-tfd')" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <div class="p-6 sm:p-10">
            <div class="flex items-center space-x-3 mb-6">
                <div class="w-10 h-10 bg-indigo-100 text-indigo-600 rounded-lg flex items-center justify-center text-xl">
                    <i class="fa-solid fa-plane-departure"></i>
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Tratamento Fora de Domicílio – TFD</h3>
            </div>

            <div class="bg-indigo-50 border-l-4 border-indigo-500 p-5 rounded-r-xl mb-8">
                <p class="text-sm text-indigo-950 leading-relaxed font-normal">
                    O <strong>Tratamento Fora do Domicílio (TFD)</strong> garante deslocamento e ajuda de custo para pacientes e acompanhante, quando necessário, atendidos na rede pública ou conveniada/contratada do SUS, que necessitem de assistência ambulatorial ou hospitalar para procedimentos de média ou alta complexidade que não sejam realizados no município de residência ou na Região de Saúde.
                </p>
            </div>

                <div class="mb-8">
                    <h4 class="text-base font-bold text-slate-900 mb-2 flex items-center">
                        <i class="fa-solid fa-user-check text-brand-600 mr-2"></i> Acesso ao TFD
                    </h4>
                    <p class="text-sm text-slate-700 leading-relaxed">
                        O paciente deve encaminhar a documentação necessária ao Setor de TFD da Secretaria Municipal de Saúde de Florianópolis para abertura ou acompanhamento do processo.
                    </p>
                </div>

                <!-- Documentos Necessários Grid -->
                <div class="mb-8">
                    <h4 class="text-base font-bold text-slate-900 mb-4 flex items-center">
                        <i class="fa-solid fa-folder-open text-brand-600 mr-2"></i> Documentos Necessários
                    </h4>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <!-- TFD Interestadual -->
                        <div class="bg-slate-50 border border-slate-200 rounded-xl p-5">
                            <span class="inline-block bg-indigo-100 text-indigo-800 text-xs font-bold px-2.5 py-1 rounded-md mb-3">TFD Interestadual</span>
                            <ul class="space-y-2.5 text-xs text-slate-700">
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Laudo médico interestadual original;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Comprovante de agendamento na Unidade de Referência (primeira consulta é agendada pelo TFD);</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia de exames complementares, quando necessário;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do CPF e RG ou certidão de nascimento para os menores de 18 anos (original e fotocópia);</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do RG;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do Cartão Nacional de Saúde;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do comprovante de residência;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia de comprovante de conta bancária ativa do paciente ou acompanhante legal;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Declaração do TFD.</span></li>
                            </ul>
                        </div>

                        <!-- TFD Intraestadual / Intermunicipal -->
                        <div class="bg-slate-50 border border-slate-200 rounded-xl p-5">
                            <span class="inline-block bg-teal-100 text-teal-800 text-xs font-bold px-2.5 py-1 rounded-md mb-3">TFD Intraestadual / Intermunicipal</span>
                            <ul class="space-y-2.5 text-xs text-slate-700">
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Laudo médico intraestadual;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Comprovante de agendamento na Unidade de Referência (primeira consulta é agendada pelo TFD);</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia de exames complementares, quando necessário;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do Cartão Nacional de Saúde;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do CPF;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Cópia do RG;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Comprovante de residência recente;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Declaração do TFD;</span></li>
                                <li class="flex items-start"><i class="fa-solid fa-circle-check text-emerald-500 mr-2 mt-0.5"></i> <span>Preenchimento de ficha de TFD com dados bancários, quando necessário ajuda de custo.</span></li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Canais para Envio, Atendimento e Formulários -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-4">
                    <div>
                        <h4 class="text-base font-bold text-slate-900 mb-4 flex items-center">
                            <i class="fa-solid fa-headset text-brand-600 mr-2"></i> Canais para Envio e Atendimento
                        </h4>
                        <div class="bg-slate-50 p-5 rounded-xl border border-slate-200 space-y-4 text-xs text-slate-700">
                            <div class="flex items-start">
                                <i class="fa-brands fa-whatsapp text-green-500 text-xl mr-3 mt-0.5"></i>
                                <div>
                                    <strong class="text-slate-900">WhatsApp / Telefone:</strong><br>
                                    <span class="text-sm font-semibold text-slate-800">(48) 9200-8373</span>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <i class="fa-solid fa-envelope text-brand-600 text-lg mr-3 mt-0.5"></i>
                                <div>
                                    <strong class="text-slate-900">E-mail:</strong><br>
                                    <span class="text-sm font-semibold text-slate-800">fpolistfd@gmail.com</span>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <i class="fa-solid fa-location-dot text-brand-600 text-lg mr-3 mt-0.5"></i>
                                <div>
                                    <strong class="text-slate-900">Atendimento Presencial:</strong><br>
                                    Secretaria Municipal de Saúde de Florianópolis<br>
                                    Av. Prof. Henrique da Silva Fontes, 6100 – Trindade – Florianópolis/SC – (Setor TFD/Alto Custo)<br>
                                    <span class="text-slate-500 font-medium">Segunda a sexta-feira, das 8h às 14h.</span>
                                </div>
                            </div>
                        </div>

                        <div class="bg-amber-50 border border-amber-200 rounded-xl p-4 mt-4 flex items-start">
                            <i class="fa-solid fa-circle-info text-amber-600 text-lg mr-3 mt-0.5"></i>
                            <p class="text-xs text-amber-900 leading-relaxed">
                                <strong>Orientação:</strong> Oriente o paciente a aguardar o retorno e <strong>não enviar mensagens adicionais</strong> antes da resposta, evitando atrasos no atendimento.
                            </p>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <!-- Cartão de Atalho para o Manual do TFD no Google Drive -->
                        <div class="bg-gradient-to-r from-indigo-900 to-slate-900 text-white p-5 rounded-xl border border-indigo-700 shadow-sm relative overflow-hidden">
                            <div class="absolute -right-3 -bottom-3 text-white/5 text-7xl font-bold pointer-events-none">
                                <i class="fa-solid fa-book-medical"></i>
                            </div>
                            <div class="relative z-10">
                                <span class="bg-amber-400 text-slate-900 text-[10px] font-extrabold px-2 py-0.5 rounded uppercase tracking-wider mb-2 inline-block">Manual Oficial 2026</span>
                                <h5 class="text-sm font-bold text-white mb-1 flex items-center gap-2">
                                    <i class="fa-solid fa-file-word text-amber-400"></i> Manual de Normatização do TFD
                                </h5>
                                <p class="text-xs text-slate-300 mb-3 leading-relaxed">
                                    Guia técnico completo com competências, regras de concessão, diárias/ajuda de custo, transporte e fluxos de trabalho do setor para consulta dos profissionais de saúde.
                                </p>
                                <a href="https://docs.google.com/document/d/1FcE2QsLcPYlRo9hUR-1IlnVjjGremh7Q/edit?usp=sharing&ouid=111490148582122841895&rtpof=true&sd=true" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-amber-400 hover:bg-amber-300 text-slate-900 font-bold px-4 py-2 rounded-lg text-xs transition-colors shadow">
                                    <i class="fa-brands fa-google-drive"></i> Abrir Manual no Google Drive <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-1"></i>
                                </a>
                            </div>
                        </div>

                        <div>
                            <h4 class="text-base font-bold text-slate-900 mb-4 flex items-center">
                                <i class="fa-solid fa-file-pdf text-brand-600 mr-2"></i> Formulários SES
                            </h4>
                            <div class="bg-slate-50 p-5 rounded-xl border border-slate-200 text-xs text-slate-700">
                                <p class="mb-4 leading-relaxed">
                                    Os anexos para preenchimento de TFD interestadual podem ser encontrados diretamente no site oficial da Secretaria de Estado da Saúde de Santa Catarina (SES/SC).
                                </p>
                                <a href="https://www.saude.sc.gov.br/index.php/pt/regulacao/tratamento-fora-do-domicilio-tfd" target="_blank" class="inline-flex items-center gap-2 bg-brand-600 hover:bg-brand-700 text-white font-bold px-4 py-2.5 rounded-lg text-xs transition-colors shadow-sm">
                                    <i class="fa-solid fa-arrow-up-right-from-square"></i> Acessar Formulários TFD (SES/SC)
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            </div>
        </div>

        <!-- Detalhamento Saúde Auditiva (Modal) -->
        <div id="modal-saude-auditiva" class="fixed inset-0 z-[100] hidden flex-col items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
          <div class="bg-white w-full max-w-4xl max-h-[90vh] overflow-y-auto rounded-2xl shadow-2xl relative animate-fadeIn">
            <button onclick="closeModal('modal-saude-auditiva')" aria-label="Fechar" class="absolute top-4 right-4 text-slate-500 hover:text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-full w-8 h-8 flex items-center justify-center transition-colors z-10"><i class="fa-solid fa-xmark"></i></button>
            <div class="p-6 sm:p-10 text-sm text-slate-700 leading-relaxed">
              <div class="flex items-center space-x-3 mb-6"><div class="w-10 h-10 bg-teal-100 text-teal-600 rounded-lg flex items-center justify-center text-xl"><i class="fa-solid fa-ear-listen"></i></div><h3 class="text-2xl font-bold text-slate-900">Saúde Auditiva</h3></div>
              <h4 class="text-lg font-bold text-teal-800 mb-3">Serviço Ambulatorial de Saúde Auditiva – SASA</h4>
              <p class="mb-5">O Serviço de Atenção à Saúde Auditiva (SASA) presta serviço aos usuários do SUS com suspeita de deficiência auditiva, perda auditiva comprovada ou para diagnóstico diferencial. O objetivo é o diagnóstico, a concessão e a adaptação dos dispositivos de Tecnologia Assistiva (aparelho auditivo de amplificação sonora individual, implante coclear, prótese ancorada no osso e sistema FM) e o acompanhamento anual.</p>
              <div class="bg-teal-50 border-l-4 border-teal-500 p-5 rounded-r-xl mb-6 space-y-3">
                <h4 class="font-bold text-teal-900">Acesso ao SASA</h4>
                <p>O paciente ou representante deve encaminhar a documentação para o <strong>Setor de Alto Custo</strong> de uma das seguintes formas:</p>
                <p><i class="fa-solid fa-location-dot text-teal-700 mr-1"></i> <strong>Presencialmente:</strong> Secretaria Municipal de Saúde – Setor Alto Custo<br>Av. Prof. Henrique da Silva Fontes, 6100 – Trindade – Florianópolis/SC<br><strong>Segunda a sexta-feira, das 8h às 14h.</strong></p>
                <p><i class="fa-solid fa-envelope text-teal-700 mr-1"></i> <strong>Por e-mail (preferencial):</strong> <a class="text-teal-700 underline break-all" href="mailto:saudeauditivafpolis@gmail.com">saudeauditivafpolis@gmail.com</a></p>
                <p><strong>Prazo de resposta para e-mails:</strong> até 2 dias úteis. Utilize preferencialmente o envio remoto para evitar deslocamentos.</p>
              </div>
              <h4 class="text-lg font-bold text-slate-900 mb-3">1. Abertura de processo novo</h4>
              <div class="space-y-4 mb-6">
                <div class="bg-slate-50 border border-slate-200 p-5 rounded-xl"><h5 class="font-bold text-teal-800 mb-2">1.1 Recém-nascido — documentação necessária</h5><ul class="list-disc pl-5 space-y-2"><li>Cópia da Caderneta de Saúde (Teste de Triagem Neonatal/Teste da Orelhinha), páginas do TESTE e do RETESTE ou o exame Bera/PEATE;</li><li>Encaminhamento para Serviço Ambulatorial de Saúde Auditiva – SASA original (<a href="https://drive.google.com/file/d/1WLp3IruDSP_ZNCThmpmjk0NL7zIx5nsH/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="text-teal-700 font-semibold underline">DOCUMENTO <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>);</li><li>Cópia de RG, CPF, CNS e comprovante de residência atualizado;</li><li>Telefones atualizados para contato, de preferência, três (3) opções.</li></ul></div>
                <div class="bg-slate-50 border border-slate-200 p-5 rounded-xl"><h5 class="font-bold text-teal-800 mb-2">1.2 Crianças, adolescentes, adultos, idosos e PCD — documentação necessária</h5><ul class="list-disc pl-5 space-y-2"><li>Encaminhamento para o SASA preenchido por Médico Otorrinolaringologista, Fonoaudiólogo ou Médico de Saúde da Família (obrigatório o documento original com assinatura e carimbo do registro profissional) – <a href="https://drive.google.com/file/d/1NhrwI1ewC-qqqgvAUXJ_7CQhjct2Hi2q/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="text-teal-700 font-semibold underline">DOCUMENTO <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>;</li><li>Cópia de RG, CPF e CNS;</li><li>Cópia do comprovante de residência atualizado em nome do usuário (caso não tenha, deverá preencher a declaração de residência e anexar ao comprovante), conforme <a href="https://drive.google.com/file/d/1qr18ikMyRny8459sjg2cuw1cLmHU7cri/view?usp=sharing" target="_blank" rel="noopener noreferrer" class="text-teal-700 font-semibold underline">DOCUMENTO <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>;</li><li>Estudantes (&gt;17 anos): atestado de frequência;</li><li>Trabalhadores (&gt;65 anos): documento comprobatório;</li><li>Audiometria atualizada (idealmente, até 1 ano);</li><li>Telefones para contato.</li></ul></div>
              </div>
              <h4 class="text-lg font-bold text-slate-900 mb-2">2. Reposição de Aparelho Auditivo de Amplificação Sonora Individual (AASI)</h4><p class="mb-4">Há três modalidades de serviço:</p>
              <div class="space-y-4 mb-6">
                <div class="bg-slate-50 border border-slate-200 p-5 rounded-xl"><h5 class="font-bold text-teal-800 mb-2">2.1 Reposição por Orçamento</h5><p class="mb-2"><strong>Para AASI estragado ou sem conserto — documentação necessária:</strong></p><ul class="list-disc pl-5 space-y-2"><li>Orçamento original da Assistência Técnica em papel timbrado, assinado e carimbado. Deve informar: quantidade (UM ou DOIS) e para qual orelha é a reposição; marca, modelo e número de série do aparelho; valor do orçamento;</li><li>Cópia do comprovante de residência;</li><li>Cópia do Cartão Nacional de Saúde (CNS);</li><li>Telefones para contato.</li></ul></div>
                <div class="bg-slate-50 border border-slate-200 p-5 rounded-xl"><h5 class="font-bold text-teal-800 mb-2">2.2 Reposição por Boletim de Ocorrência Policial – BO</h5><p class="mb-2"><strong>Para perda ou roubo de AASI — documentação necessária:</strong></p><ul class="list-disc pl-5 space-y-2"><li>BO informando a quantidade (UM ou DOIS aparelhos), qual orelha (direita ou esquerda) e o número de série do(s) aparelho(s);</li><li>Cópia do comprovante de residência;</li><li>Cartão Nacional de Saúde – CNS;</li><li>Telefones para contato.</li></ul></div>
                <div class="bg-slate-50 border border-slate-200 p-5 rounded-xl"><h5 class="font-bold text-teal-800 mb-2">2.3 Checklist do Prestador</h5><p>Substitui a reposição por orçamento quando não houver possibilidade de emissão de um laudo da assistência técnica.</p><ul class="list-disc pl-5 mt-2"><li>Será preenchido pelo fonoaudiólogo ou assistente social do SASA.</li></ul></div>
              </div>
              <div class="bg-teal-50 border border-teal-200 p-5 rounded-xl space-y-2"><h4 class="font-bold text-teal-900">Contatos do SASA</h4><p><i class="fa-solid fa-phone mr-2"></i>Telefones: <a href="tel:+554832391576" class="underline">(48) 3239-1576</a> ou <a href="tel:+554832391603" class="underline">3239-1603</a></p><p><i class="fa-solid fa-envelope mr-2"></i>E-mail para envio de documentos: <a href="mailto:saudeauditivafpolis@gmail.com" class="text-teal-700 underline break-all">saudeauditivafpolis@gmail.com</a></p><p><i class="fa-solid fa-envelope mr-2"></i>E-mail para dúvidas de Florianópolis e outros municípios: <a href="mailto:sasaregfpolis@gmail.com" class="text-teal-700 underline break-all">sasaregfpolis@gmail.com</a></p></div>
            </div>
          </div>
        </div>
    </section>

    <section id="faq" class="py-12 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <details class="portal-drawer group max-w-7xl mx-auto" id="drawer-faq">
        <summary class="list-none cursor-pointer bg-white border border-slate-200 rounded-2xl shadow-sm px-5 sm:px-7 py-5 flex items-center justify-between gap-4 hover:border-brand-300 transition-colors" style="list-style:none">
          <span class="flex items-center gap-4 min-w-0"><span class="w-11 h-11 shrink-0 rounded-xl bg-indigo-50 text-brand-700 flex items-center justify-center"><i class="fa-solid fa-circle-question text-lg"></i></span><span><span class="block text-lg sm:text-xl font-bold text-slate-900">Perguntas Frequentes (FAQ)</span><span class="block text-sm text-slate-500 mt-1">Clique para consultar as perguntas e respostas</span></span></span>
          <i class="fa-solid fa-chevron-down text-slate-500 transition-transform group-open:rotate-180" aria-hidden="true"></i>
        </summary>
        <div class="pt-6"><div class="text-center mb-8"><h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Perguntas Frequentes (FAQ)</h2><p class="text-slate-600 text-sm mt-1">Encontre orientações sobre agendamentos, exames e encaminhamentos</p></div>
<div class="max-w-5xl mx-auto"><div class="relative mb-5"><i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i><input id="faq-search" type="search" oninput="filterFaq()" placeholder="Buscar uma dúvida ou palavra-chave..." aria-label="Pesquisar perguntas frequentes" class="w-full bg-white border border-slate-200 rounded-xl py-3 pl-11 pr-4 text-sm text-slate-700 focus:outline-none focus:ring-2 focus:ring-brand-500 shadow-sm"></div>
<p id="faq-no-results" class="hidden text-center text-sm text-slate-500 py-8">Nenhuma pergunta encontrada. Experimente outro termo.</p>
<div class="grid grid-cols-1 lg:grid-cols-2 gap-5" id="faq-groups"><div class="faq-category bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden"><div class="px-5 py-4 bg-slate-50 border-b border-slate-100 flex items-center gap-3"><i class="fa-solid fa-computer text-brand-600"></i><h3 class="text-sm sm:text-base font-bold text-slate-800">Orientações e sistemas</h3></div><div class="divide-y divide-slate-100"><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como é realizada a regulação de uma consulta ou exame?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">
                    A solicitação é inserida no sistema de regulação pelo profissional de saúde da Unidade Básica de Saúde (UBS). A equipe médica reguladora avalia a justificativa clínica e classifica o risco/prioridade conforme os protocolos municipais.
                </p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Onde posso consultar a posição da minha solicitação?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">
                    O acompanhamento pode ser feito diretamente na sua Unidade Básica de Saúde (UBS) de referência ou através do portal do SUS / Alô Saúde Floripa.
                </p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>O que fazer quando não encontro um exame, consulta ou procedimento no CELK?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Primeiro, procurar através da lupa por nomenclaturas alternativas. Em casos de exames de imagem, solicitar ao médico da família um equivalente dentre as possibilidades disponíveis que possam contemplar o quadro clínico do paciente.</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como solicitar prioridade para agendamento no CELK e SISREG?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">CELK: inserir os dados novos na solicitação e enviar para a fila regulada. Também pode ser enviado EMAIL para a Regulação como reforço.</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SISREG: enviar EMAIL para a Central Estadual de Regulação (CER) solicitando devolução da solicitação para inclusão de novos dados. (CER@saude.sc.gov.br)</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como reagendar pacientes que faltaram?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Inserir a solicitação na agenda correspondente informando sobre a falta e os dados clínicos. Caso a solicitação seja da linha de cuidado da oftalmologia (exames e consultas), inserir uma solicitação em: SMS – consulta em oftalmologia adulto/pediatria informando sobre a falta, data do agendamento perdido e os dados clínicos.</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Qual a diferença das agendas SMS, SES e MH?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Agendas SMS – são os serviços oferecidos pela rede municipal e regulados pela Gerência de Regulação em Saúde de Florianópolis.</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Agedas SES – são os serviços oferecidos pela rede estadual e regulados pela central de Regulação estadual.</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Agendas MH – são agendas internas de uso exclusivo do Multihospital</p>
</details></div></div><div class="faq-category bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden"><div class="px-5 py-4 bg-slate-50 border-b border-slate-100 flex items-center gap-3"><i class="fa-solid fa-calendar-check text-brand-600"></i><h3 class="text-sm sm:text-base font-bold text-slate-800">Agendamentos e prestadores</h3></div><div class="divide-y divide-slate-100"><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>O CS pode inserir APAC do procedimento oftalmológico e exame OCT no SISREG?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Não, as APACs de procedimentos oftalmológicos e de OCT não podem ser inseridas no SISREG diretamente pelo CS, é necessário enviar cópia da solicitação para o setor de Alto Custo – (48) 98856-2156.</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>O que fazer quando o prestador não realizou exame, consulta e/ou procedimento?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SE O PRESTADOR FOR O MULTIHOSPITAL ENVIAR O EMAIL PARA asshue.sms@gmail.com. PARA OS DEMAIS PRESTADORES ENVIE EMAIL PARA O GECOA gecoa.sms@pmf.sc.gov.br</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como referenciar um paciente com suspeita de câncer?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">A linha de cuidado em oncologia ofertada pela SES têm três portas de entrada para adulto: consulta em ortopedia oncologia (para casos de neoplasia malígna óssea); consulta em hematologia oncologia (para casos de neoplasia malígna hematopoiética) consulta em oncologia clínica (os demais casos). Na faixa pediátrica, encaminhar para consulta em oncologia pediatria.</p>
</details></div></div><div class="faq-category bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden"><div class="px-5 py-4 bg-slate-50 border-b border-slate-100 flex items-center gap-3"><i class="fa-solid fa-stethoscope text-brand-600"></i><h3 class="text-sm sm:text-base font-bold text-slate-800">Encaminhamentos e especialidades</h3></div><div class="divide-y divide-slate-100"><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Quais cirurgias são feitas pela agenda: SMS - consulta em cirurgia geral?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Adulto: hérnia inguinal; hérnia incisional; hidrocele; varicocele e postectomia.</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Pediátrica: postectomia a partir de 6 anos</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como solicitar exames genéticos?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Não há agenda específica para solicitação de exames genéticos, os casos devem ser referenciados para as agendas: SES – consulta em genética (pediatria) e SES – consulta genética médica (adulto), conforme protocolo da especialidade</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>O que fazer quando o paciente não consegue agendamento com o prestador?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SE O PRESTADOR FOR O MULTIHOSPITAL ENVIAR O EMAIL PARA asshue.sms@gmail.com. PARA OS DEMAIS PRESTADORES ENVIE EMAIL PARA O GECOA gecoa.sms@pmf.sc.gov.br</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como encaminhar para fazer diagnóstico de fibrose cística em crianças?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Encaminhar para a agenda SES – consulta em pneumologia pediátrica.</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como encaminhar para fazer aparelho auditivo?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Acessar o link com as orientações SASA (<a class="text-brand-600 underline hover:text-brand-700" href="https://drive.google.com/file/d/1WLp3IruDSP_ZNCThmpmjk0NL7zIx5nsH/view?usp=sharing" rel="noopener noreferrer" target="_blank">Documento</a>)</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como encaminhar para o instituto de arritmias de cardiologia?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Encaminhar para a agenda SES – consulta em cardiologia para eletrofisiologia – adulto TCGA.</p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como inserir encaminhamentos com indicação de cirurgia otorrinolaringológica?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Pedriátrico: não temos acesso direto as agendas cirúrgicas pediátricas, inserir diretamente em SES – consulta em otorrinolaringologia pediatria.</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Adulto: conforme patologia/ cirurgia apresentada</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SES – consulta em otorrinolaringologia laringe</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SES- consulta em otorrinolaringologia nariz/ seios paranasais</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SES- consulta em otorrinolaringologia orofaringe</p>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">SES- consulta em otorrinolaringologia ouvido</p>
</details></div></div><div class="faq-category bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden"><div class="px-5 py-4 bg-slate-50 border-b border-slate-100 flex items-center gap-3"><i class="fa-solid fa-file-medical text-brand-600"></i><h3 class="text-sm sm:text-base font-bold text-slate-800">Exames e procedimentos</h3></div><div class="divide-y divide-slate-100"><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Quais documentos são necessários para dar entrada no TFD?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">
                    É necessário apresentar o laudo médico preenchido e assinado, documento de identificação com foto, CPF, Cartão SUS e comprovante de residência no município de Florianópolis.
                </p>
</details><details class="faq-question group px-5 py-4 [&amp;_summary::-webkit-details-marker]:hidden">
<summary class="flex items-start justify-between gap-3 font-semibold text-slate-800 text-sm leading-relaxed cursor-pointer list-none">
<span>Como solicitar gasometria venosa?</span>
<span class="transition group-open:rotate-180"><i class="fa-solid fa-chevron-down text-xs text-slate-400"></i></span>
</summary>
<p class="mt-3 text-sm text-slate-600 leading-relaxed">Solicitar em SES – grupo diagnóstico em laboratório clínico, como gasometria (PH, PCO2, PO2, bicarbonato AS2 – excesso ou défcit base) e informar nos dados clínicos que se trata de uma gasometria venosa.</p>
</details></div></div></div></div></div>
      </details>
    </section>

    <section id="downloads" class="py-12 bg-slate-100 border-t border-slate-200">
      <details class="portal-drawer group max-w-7xl mx-auto" id="drawer-downloads">
        <summary class="list-none cursor-pointer bg-white border border-slate-200 rounded-2xl shadow-sm px-5 sm:px-7 py-5 flex items-center justify-between gap-4 hover:border-brand-300 transition-colors" style="list-style:none">
          <span class="flex items-center gap-4 min-w-0"><span class="w-11 h-11 shrink-0 rounded-xl bg-indigo-50 text-brand-700 flex items-center justify-center"><i class="fa-solid fa-folder-open text-lg"></i></span><span><span class="block text-lg sm:text-xl font-bold text-slate-900">Downloads e Documentos</span><span class="block text-sm text-slate-500 mt-1">Clique para visualizar os arquivos disponíveis</span></span></span>
          <i class="fa-solid fa-chevron-down text-slate-500 transition-transform group-open:rotate-180" aria-hidden="true"></i>
        </summary>
        <div class="pt-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-center justify-between mb-8">
                <div>
                    <h2 class="text-2xl font-bold text-slate-900">Downloads e Documentos</h2>
                    <p class="text-xs text-slate-500 mt-1">Acesse formulários, termos, guias e manuais oficiais</p>
                </div>
                <div class="mt-4 md:mt-0">
                    <span class="text-xs text-slate-600 bg-white border border-slate-200 px-3 py-1.5 rounded-lg font-medium shadow-sm">
                        <i class="fa-solid fa-folder-open text-brand-600 mr-1"></i> Arquivos Oficiais
                    </span>
                </div>
            </div>

            <div class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm divide-y divide-slate-100" id="files-list">
                <!-- Manual do TFD Item na lista de arquivos -->
                <div class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between hover:bg-indigo-50/50 transition-colors file-row bg-indigo-50/20">
                    <div class="flex items-start space-x-3 mb-3 sm:mb-0">
                        <div class="text-indigo-600 text-2xl mt-0.5"><i class="fa-solid fa-book-medical"></i></div>
                        <div>
                            <div class="flex items-center gap-2">
                                <h4 class="text-sm font-bold text-slate-900">Manual de Normatização do TFD (SMS Florianópolis - 2026)</h4>
                                <span class="bg-amber-100 text-amber-800 text-[10px] font-bold px-1.5 py-0.5 rounded uppercase">Destaque</span>
                            </div>
                            <p class="text-xs text-slate-500">Documento de orientação técnica dos fluxos, diretrizes e processos de trabalho do TFD para profissionais de saúde.</p>
                        </div>
                    </div>
                    <a href="https://docs.google.com/document/d/1FcE2QsLcPYlRo9hUR-1IlnVjjGremh7Q/edit?usp=sharing&ouid=111490148582122841895&rtpof=true&sd=true" target="_blank" rel="noopener noreferrer" class="self-start sm:self-auto bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold px-4 py-2 rounded-lg transition-colors flex items-center shadow-sm">
                        <i class="fa-brands fa-google-drive mr-1.5"></i> Abrir no Drive
                    </a>
                </div>

                <!-- File Item 1 -->
                <div class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between hover:bg-slate-50 transition-colors file-row">
                    <div class="flex items-start space-x-3 mb-3 sm:mb-0">
                        <div class="text-red-500 text-2xl mt-0.5"><i class="fa-solid fa-file-pdf"></i></div>
                        <div>
                            <h4 class="text-sm font-semibold text-slate-800">Apresentação Gerência de Regulação</h4>
                            <p class="text-xs text-slate-500">Documento oficial com os fluxos assistenciais da regulação municipal.</p>
                        </div>
                    </div>
                    <a href="https://regulacaosmsfloripa.com/wp-content/uploads/2025/07/EDITANDO-KARINA-Apresentacao-Gerencia-2023.pdf" target="_blank" class="self-start sm:self-auto bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold px-4 py-2 rounded-lg transition-colors flex items-center">
                        <i class="fa-solid fa-download mr-1.5"></i> Baixar PDF
                    </a>
                </div>

                <!-- File Item 2 -->
                <div class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between hover:bg-slate-50 transition-colors file-row">
                    <div class="flex items-start space-x-3 mb-3 sm:mb-0">
                        <div class="text-blue-500 text-2xl mt-0.5"><i class="fa-solid fa-file-image"></i></div>
                        <div>
                            <h4 class="text-sm font-semibold text-slate-800">Diretrizes de Saúde Auditiva</h4>
                            <p class="text-xs text-slate-500">Fluxo para encaminhamento e agendamento na rede audiológica.</p>
                        </div>
                    </div>
                    <a href="https://regulacaosmsfloripa.com/wp-content/uploads/2025/07/Saude-Auditiva.png" target="_blank" class="self-start sm:self-auto bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold px-4 py-2 rounded-lg transition-colors flex items-center">
                        <i class="fa-solid fa-eye mr-1.5"></i> Visualizar Imagem
                    </a>
                </div>

                <!-- File Item 3 -->
                <div class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between hover:bg-slate-50 transition-colors file-row">
                    <div class="flex items-start space-x-3 mb-3 sm:mb-0">
                        <div class="text-blue-500 text-2xl mt-0.5"><i class="fa-solid fa-file-image"></i></div>
                        <div>
                            <h4 class="text-sm font-semibold text-slate-800">Protocolo do Multi Hospital</h4>
                            <p class="text-xs text-slate-500">Encaminhamento para atendimentos hospitalares pactuados.</p>
                        </div>
                    </div>
                    <a href="https://regulacaosmsfloripa.com/wp-content/uploads/2025/07/Copia-de-Copia-de-Copia-de-MULTI-HOSPITAL-.png" target="_blank" class="self-start sm:self-auto bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold px-4 py-2 rounded-lg transition-colors flex items-center">
                        <i class="fa-solid fa-eye mr-1.5"></i> Visualizar Imagem
                    </a>
                </div>
            </div>
        </div>
    </div>
      </details>
    </section>

    <footer id="contato" class="bg-slate-900 text-slate-300 mt-auto pt-12 pb-8 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-slate-800">
                <!-- Col 1 -->
                <div>
                    <h3 class="text-white font-bold text-base mb-3 flex items-center">
                        <i class="fa-solid fa-hospital-user text-brand-500 mr-2"></i> Regulação SMS Floripa
                    </h3>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Gerência de Regulação da Secretaria Municipal de Saúde de Florianópolis - SC.
                        Trabalhando para um acesso justo, transparente e ágil aos serviços do SUS.
                    </p>
                </div>

                <!-- Col 2 -->
                <div>
                    <h4 class="text-white font-semibold text-sm mb-3">Links Úteis</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="https://www.pmf.sc.gov.br" target="_blank" class="hover:text-white transition-colors"><i class="fa-solid fa-chevron-right text-[10px] mr-1 text-slate-500"></i> Prefeitura de Florianópolis</a></li>
                        <li><a href="https://saude.sc.gov.br" target="_blank" class="hover:text-white transition-colors"><i class="fa-solid fa-chevron-right text-[10px] mr-1 text-slate-500"></i> Secretaria de Estado da Saúde (SES/SC)</a></li>
                        <li><a href="#ofertas-servicos" class="hover:text-white transition-colors"><i class="fa-solid fa-chevron-right text-[10px] mr-1 text-slate-500"></i> Ofertas de Serviços e Protocolos</a></li>
                    </ul>
                </div>

                <!-- Col 3 -->
                <div>
                    <h4 class="text-white font-semibold text-sm mb-3">Atendimento e Contato</h4>
                    <div class="space-y-2 text-xs text-slate-400 mb-5">
                        <p class="flex items-start"><i class="fa-solid fa-location-dot mt-0.5 mr-2 text-brand-500"></i> Florianópolis - Santa Catarina, Brasil</p>
                        <p class="flex items-center"><i class="fa-solid fa-envelope mr-2 text-brand-500"></i> regulacao@floripa.sc.gov.br</p>
                        <p class="flex items-center"><i class="fa-solid fa-clock mr-2 text-brand-500"></i> Segunda a Sexta: 08:00 às 17:00</p>
                    </div>
                </div>
            </div>

            <div class="pt-6 text-center text-xs text-slate-500 flex flex-col sm:flex-row justify-between items-center">
                <p>&copy; <span id="year"></span> Regulação SMS Florianópolis. Todos os direitos reservados.</p>
                <p class="mt-2 sm:mt-0">Hospedado via GitHub Pages</p>
            </div>
        </div>
    </footer>

    <script>
        // Dynamic current year
        document.getElementById('year').textContent = new Date().getFullYear();

        // Mobile drawer toggle
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Mobile dropdown toggle
        const mobileDropdownBtn = document.getElementById('mobile-dropdown-btn');
        const mobileDropdownMenu = document.getElementById('mobile-dropdown-menu');
        const mobileDropdownIcon = document.getElementById('mobile-dropdown-icon');

        if (mobileDropdownBtn) {
            mobileDropdownBtn.addEventListener('click', () => {
                mobileDropdownMenu.classList.toggle('hidden');
                mobileDropdownIcon.classList.toggle('rotate-180');
            });
        }

        // Mobile dropdown toggle 2 (Alto Custo / TFD)
        const mobileDropdownBtn2 = document.getElementById('mobile-dropdown-btn-2');
        const mobileDropdownMenu2 = document.getElementById('mobile-dropdown-menu-2');
        const mobileDropdownIcon2 = document.getElementById('mobile-dropdown-icon-2');

        if (mobileDropdownBtn2) {
            mobileDropdownBtn2.addEventListener('click', () => {
                mobileDropdownMenu2.classList.toggle('hidden');
                mobileDropdownIcon2.classList.toggle('rotate-180');
            });
        }

        // Pesquisa global no conteúdo HTML desta página (não pesquisa dentro dos PDFs do Drive).
        const normalizeSearch = value => (value || '').toLocaleLowerCase('pt-BR')
            .normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/\s+/g, ' ').trim();

        function getSearchIndex() {
            const results = [];
            const add = (title, description, modalId, url, anchor) => {
                if (title && title.trim()) results.push({title: title.trim(), description: (description || '').trim(), modalId, url, anchor});
            };
            // Cada protocolo vira um resultado próprio, com link direto para seu documento.
            document.querySelectorAll('#modal-especialidades .protocol-item, #modal-odontologia .odontologia-protocol-item, #modal-exames .exames-protocol-item').forEach(el => {
                const title = el.querySelector('h5')?.textContent || '';
                const modalId = el.closest('[id^="modal-"]')?.id;
                const url = el.querySelector('a[href^="https://"]')?.href || null;
                add(title, modalId === 'modal-odontologia' ? 'Odontologia' : modalId === 'modal-exames' ? 'Exames' : 'Especialidades', modalId, url, null);
            });
            document.querySelectorAll('#modal-exames .exames-protocol-item h6').forEach(h => {
                const a = h.parentElement.querySelector('a[href]');
                add(h.textContent, 'Exames — Ressonância ou Tomografia', 'modal-exames', a?.href || null, null);
            });
            document.querySelectorAll('#modal-portarias-normativas .portaria-item').forEach(el => {
                add(el.querySelector('h4')?.textContent || '', 'Portarias e Normativas', 'modal-portarias-normativas', el.querySelector('a[href]')?.href || null, null);
            });
            // Documentos disponíveis na área de downloads.
            document.querySelectorAll('.file-row').forEach(el => {
                const title = el.querySelector('h4')?.textContent || '';
                const description = el.querySelector('p')?.textContent || '';
                add(title, 'Downloads e Documentos — ' + description, null, el.querySelector('a[href]')?.href || null, 'downloads');
            });
            // Informações das janelas e suas subseções, inclusive SASA, SES, TFD e APAC.
            document.querySelectorAll('[id^="modal-"]').forEach(modal => {
                const modalTitle = modal.querySelector('h3')?.textContent?.trim() || modal.id.replace('modal-', '');
                add(modalTitle, modal.textContent.slice(0, 9000), modal.id, null, null);
                modal.querySelectorAll('h4, h5').forEach(h => {
                    if (h.closest('.protocol-item, .odontologia-protocol-item, .exames-protocol-item')) return;
                    const section = h.closest('section, article, details, .rounded-xl') || h.parentElement;
                    add(h.textContent, modalTitle + ' — ' + (section?.textContent || '').slice(0, 1500), modal.id, null, null);
                });
            });
            // Seções e cartões visíveis da página.
            document.querySelectorAll('.item-card, #faq details, #noticias article').forEach(el => {
                const title = el.querySelector('h3, h4, summary')?.textContent || '';
                add(title, el.textContent.slice(0, 1000), null, null, el.id || el.closest('section[id]')?.id);
            });
            return results;
        }
        const globalSearchIndex = getSearchIndex();
        function filterItems() {
            const query = normalizeSearch(document.getElementById('search-input').value);
            const panel = document.getElementById('search-results');
            panel.replaceChildren();
            if (!query) { panel.classList.add('hidden'); return; }
            const terms = query.split(' ').filter(Boolean);
            const matches = globalSearchIndex.filter(item => {
                const haystack = normalizeSearch(item.title + ' ' + item.description);
                return terms.every(term => haystack.includes(term));
            }).sort((a,b) => {
                const score = item => normalizeSearch(item.title).includes(query) ? 0 : 1;
                return score(a) - score(b);
            }).slice(0, 30);
            panel.classList.remove('hidden');
            const heading = document.createElement('p');
            heading.className = 'px-4 py-2 text-xs text-slate-500 border-b border-slate-100';
            heading.textContent = matches.length ? `Resultados encontrados: ${matches.length}${matches.length === 30 ? ' (exibindo até 30)' : ''}` : 'Nenhum resultado encontrado. Tente outro termo.';
            panel.appendChild(heading);
            matches.forEach(item => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'block w-full text-left px-4 py-3 border-b border-slate-100 hover:bg-brand-50 focus:bg-brand-50 focus:outline-none';
                const title = document.createElement('span');
                title.className = 'block text-sm font-semibold text-brand-700';
                title.textContent = item.title;
                const sub = document.createElement('span');
                sub.className = 'block text-xs text-slate-500 mt-1';
                sub.textContent = item.url ? 'Abrir documento' : item.modalId ? 'Ver informações na seção' : 'Ir para a seção';
                btn.append(title, sub);
                btn.addEventListener('click', () => {
                    panel.classList.add('hidden');
                    if (item.url) window.open(item.url, '_blank', 'noopener,noreferrer');
                    else if (item.modalId) openModal(item.modalId);
                    else if (item.anchor) document.getElementById(item.anchor)?.scrollIntoView({behavior:'smooth'});
                });
                panel.appendChild(btn);
            });
        }

        // Filter search specifically for the Specialties Modal
        function filterModalProtocolos() {
            const query = document.getElementById('search-modal-protocolos').value.toLowerCase();
            const items = document.querySelectorAll('.protocol-item');

            items.forEach(item => {
                const text = item.textContent.toLowerCase();
                item.style.display = text.includes(query) ? 'flex' : 'none';
            });
        }

        function filterModalExames() {
            const query = normalizeSearch(document.getElementById('search-modal-exames').value);
            document.querySelectorAll('.exames-protocol-item').forEach(item => {
                item.style.display = normalizeSearch(item.textContent).includes(query) ? '' : 'none';
            });
        }

        // Filtro exclusivo dos protocolos de Odontologia
        function filterModalOdontologia() {
            const query = document.getElementById('search-modal-odontologia').value.toLocaleLowerCase('pt-BR');
            document.querySelectorAll('.odontologia-protocol-item').forEach(item => {
                item.style.display = item.textContent.toLocaleLowerCase('pt-BR').includes(query) ? 'flex' : 'none';
            });
        }

        // --- Funções para controle das Janelas Modais (APAC, TFD, Saúde Auditiva) ---
        function openModal(modalId) {
            const modal = document.getElementById(modalId);
            if (modal) {
                modal.classList.remove('hidden');
                modal.classList.add('flex');
                document.body.classList.add('overflow-hidden'); // Bloqueia rolagem do fundo
            }
        }

        function closeModal(modalId) {
            const modal = document.getElementById(modalId);
            if (modal) {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
                document.body.classList.remove('overflow-hidden'); // Restaura rolagem normal da página
            }
        }

        // Fechar a modal ao clicar fora da área de conteúdo (no fundo escurecido)
        window.addEventListener('click', function(event) {
            if (event.target.classList.contains('fixed') && event.target.id.startsWith('modal-')) {
                closeModal(event.target.id);
            }
        });
    
    function filterFaq() {
        const input = document.getElementById('faq-search');
        if (!input) return;
        const term = input.value.trim().toLocaleLowerCase('pt-BR');
        let found = 0;
        document.querySelectorAll('#faq .faq-category').forEach(category => {
            let visible = 0;
            category.querySelectorAll('.faq-question').forEach(item => {
                const match = item.textContent.toLocaleLowerCase('pt-BR').includes(term);
                item.classList.toggle('hidden', !match);
                if (match) { visible++; found++; }
            });
            category.classList.toggle('hidden', !visible);
        });
        document.getElementById('faq-no-results').classList.toggle('hidden', found !== 0);
    }

    // Abre as gavetas quando o usuário acessa FAQ ou Downloads pelo menu/âncoras.
    function abrirGavetaDaAncora() {
        const id = window.location.hash.replace('#', '');
        if (id === 'faq' || id === 'downloads') {
            const drawer = document.getElementById('drawer-' + id);
            if (drawer) drawer.open = true;
        }
    }
    window.addEventListener('hashchange', abrirGavetaDaAncora);
    document.addEventListener('DOMContentLoaded', abrirGavetaDaAncora);
    document.addEventListener('click', function(event) {
        const anchor = event.target.closest('a[href]');
        if (!anchor) return;
        const hash = anchor.hash;
        if (hash === '#faq' || hash === '#downloads') {
            const drawer = document.getElementById('drawer-' + hash.slice(1));
            if (drawer) drawer.open = true;
        }
    });
</script>
</body>
</html>
