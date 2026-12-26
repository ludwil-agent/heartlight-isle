# Heartlight Isle — Diário do projeto 💡💗

## 2026-12-26 — Nascimento
- Wilson mandou uma referência (história do casal vira jogo de ilha com carta no farol, envio por link/QR) e pediu a nossa versão: telas mais bonitas, personagens 64 bits parecidos com as fotos, várias telinhas, mais ideias, ar romântico de presente, nome delegado, EN padrão + PT/ES, vitrines depois do ok dele.
- Referência usada só como inspiração de ideia: nome, arte, textos e código 100% originais nossos.
- Nome escolhido: **Heartlight Isle** — "Turn your love story into a tiny island game."
- Construído em um `index.html` único: criador em 4 passos (casal, personagens pixel com foto de referência, até 8 lembranças com foto, carta do farol), ilha pixel explorável em canvas (teclado + joystick), missões (lembranças 📸, 5 corações 💗, 3 lanternas 🏮), parceiro esperando no farol, carta + final com contador de dias + confete de corações, música sintetizada com mute, link presente com a história codificada na URL + QR Code no navegador, demo fictícia Alex & Maya.
- Limite honesto declarado na tela e no README: personagem montado por escolhas inspiradas na foto (sem IA de imagem paga, sem promessa de idêntico); fotos alongam o link (aviso na tela); QR para links até tamanho seguro.
- Direitos: PolyForm Noncommercial 1.0.0 + NOTICE.md (Wilson de Jesus, Ludwil Unity, © 2026), padrão de todos os projetos abertos.
- Testes: autoteste `?test=1` 18/18 (paridade i18n EN/PT/ES, ida e volta do link com unicode, cliques simulados demo → memória → coração → farol → carta → final → link), conferência visual da home e do jogo por captura. Varredura de segredos/dados pessoais limpa; nenhuma foto ou dado do Wilson/Ludmila (demo fictícia).
- Publicado: GitHub aberto + GitHub Pages. Vitrine preparada em `VITRINE.md`, **não publicada** — aguardando ok do Wilson.


## 2026-12-26 — Versão 3D adulta e romântica 💡💗
- Wilson pediu: personagens em 3D bonito (não pixel bobinho), resolução bem melhor, mais ideias para não ficar facinho/bobinho, mais adulto e mais romântico no desenho e no cenário.
- Feito: ilha 3D de verdade (Three.js r128 embutido no repo, sem depender de CDN; QR também embutido), casal adulto estilizado montado pelas escolhas do criador (pele/cabelo/roupa) andando com animação de passos/braços, parceira esperando no farol acenando, câmera seguindo em terceira pessoa, resolução até 2x a do aparelho, sombras suaves.
- Cenário: pôr do sol que escurece até noite estrelada conforme o progresso, mar animado com espuma, farol listrado com feixe giratório ao desbloquear, árvores (algumas de flores rosas), flores, pedras, nuvens, vaga-lumes e chuva de pétalas nos momentos grandes.
- Ideias novas implementadas: constelação em forma de coração sobre o farol (cada lembrança acende uma estrela ✨), puzzle das lanternas em sequência (pedra da pista 🌙 → ⭐ → 💗, vaga-lumes se juntam na próxima, ordem errada não acende e dá dica gentil), mirante com telescópio 🔭 para rever lembranças encontradas, escolha de final no criador (carta / pedido 💍 / renovação de votos 💞), música mais rica (pads quentes + melodia + baixo suave), tipografia serifada adulta e ilustração da home refeita suave (sem pixel).
- Mantido: criador 4 passos, lembranças com foto, carta no farol, link+QR, EN/PT/ES, PolyForm+NOTICE, demo Alex & Maya, sem backend, sem dados do Wilson/Ludmila, arte original. Fallback 2D honesto (mesma lógica/quests) se o aparelho não rodar WebGL, com aviso na tela.
- Testes: autoteste `?test=1` 32/32 (inclui 3D construído, constelação, pedra/mirante, ordem errada/certa das lanternas, final com pedido) e `?test=1&mode=2d` 29/29 no fallback; capturas conferidas da home, do jogo 3D no nascimento e da área do farol com a parceira. Limite honesto: personagem montado por escolhas inspiradas na foto (sem IA de imagem paga, sem promessa de idêntico); fotos alongam o link.
- Vitrine continua **não publicada** — textos atualizados para 3D em `VITRINE.md`, aguardando ok do Wilson.

## Próximos passos (com ok do Wilson)
- Publicar nas vitrines (AI Lounge, Product Hunt, Indie Hackers, Dev.to, Reddit, X, Peerlist, LinkedIn).
- Ideias futuras: temas de ilha (praia, neve, outono), música do casal por link do YouTube na tela final, modo aniversário de namoro/casamento, carta com voz gravada.
