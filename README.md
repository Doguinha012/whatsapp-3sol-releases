<div align="center">

<img src="assets/logo.gif" alt="WhatsApp 3 Sol Logo" width="128" />

# ☀️ Whatsapp 3Sol 1.67

**Aplicativo desktop multi-contas para Windows baseado no WhatsApp Web, com sessões isoladas, privacidade granular, fixação ilimitada de conversas, eventos sazonais, inventário/conquistas, transcrição 100% offline e personalização visual completa.**

[![Version](https://img.shields.io/badge/versão-1.67_(updater_v3.8.0)-f97316?style=for-the-badge)](https://github.com/Doguinha012/whatsapp-3sol-releases/releases)
[![Platform](https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge&logo=windows)](#)
[![Clematis](https://img.shields.io/badge/Clematis_Player-GitHub-6366f1?style=for-the-badge)](https://github.com/Doguinha012/Clematis-Player)

</div>

---

## 🎉 Novidades da Versão — Whatsapp 3Sol 1.67 (Build Interno `v3.8.0`)

> [!NOTE]
> Para manter a atualização automática funcionando para quem já usa a versão `3.7.2`, o nome exibido e de lançamento é **Whatsapp 3Sol 1.67**, enquanto a versão interna comparada pelo atualizador é **`3.8.0`** (`> 3.7.2`).

### ✨ Eventos, Check-in, Moedas & Lojas
- **Central de Eventos & Lojas:** Novo botão **Eventos** na barra superior com lista de eventos ativos/descobertos, status claro e carteira própria com **Zaps** + moedas exclusivas de cada evento (**Moeda de Natal**, **Moeda da Virada** e **Moeda do Bad Sun**).
- **Check-in Diário:** Resgate diário progressivo em calendário próprio com recompensas em **Zaps** e moedas do evento, bônus de dias especiais e conquista de participação completa (quem já resgatou em dias anteriores mantém todo o saldo e histórico intactos).
- **Lojas Exclusivas & Posse Real (`Você já tem`):** Compre temas e efeitos visuais permanentes, além de itens decorativos únicos que travam automaticamente em **Você já tem** após a compra, sem duplicar no inventário nem cobrar em clique duplo. Itens gratuitos essenciais exibem ícone de presente até o resgate.

### 🎒 Inventário, Conquistas & Decoração de Tela
- **Inventário & Conquistas Versionados:** Mochila persistente em arquivo dedicado (protegida contra resets comuns), sem pontuação artificial (`pts`), filtros de conquistas por categoria e descrição oculta (`???`) até a conquista ser desbloqueada.
- **Decorar Tela com Grade & Encaixe Inteligente:** Posicione itens colecionáveis e **Luzinhas de Natal** com física de corda, vento sincronizado e caixinha controladora de modos (`Aleatório`, `Normal`, `Festa`, `Cor Única`, `Onda`, `Respiração`, `Vagalume` e `Desligado`). Inclui **Grade / Encaixe inteligente** com guias visuais de alinhamento (segure `Alt` para posicionar livremente).
- **Envio como Figurinha:** Itens colecionáveis selecionados permitem envio seguro para a conversa aberta após confirmação explícita.

### 🎄 Natal do 3Sol (`19/12 – 30/12`), 🎆 Ano Novo (`30/12 – 08/01`) & ☀️ Bad Sun
- **Natal do 3Sol:** Começa em **19/12** com check-in de **19/12 a 30/12** (preservando normalmente qualquer resgate anterior de 18/12). Traz tema natalino desbloqueável, gorros festivos em avatares circulares, neve em cristais acumulada e arrastável para fora da tela e surpresa interativa em **25/12** com presentes em alturas ajustadas e troféu com som clássico.
- **Ano Novo & Virada:** Contagem regressiva no cabeçalho, transição automática da virada `00:00` pelo relógio do sistema (uma única vez por edição) com confetes e fogos, **Champanhe colecionável** estourável e efeito visual bêbado com desfoque suave e saída limpa no `Esc`.
- **Bad Sun:** Nome padronizado apenas como **Bad Sun**, com precedência visual no dia 24, sons temáticos restritos ao evento ativo e paralaxe em camadas corrigido também para quem usa papel de parede personalizado.

### 🎞️ Figurinhas com Áudio & Melhorias de Interface
- **Figurinhas com Áudio:** Detecção e controles configuráveis (`Manual`, `Ao passar o mouse`, `Última visível`, `Todas visíveis`), suporte a exportação local em `.mp4`, `.gif` e `.mp3`, além de aviso honesto quando o WhatsApp Web mantém a mídia bloqueada até o primeiro toque manual.
- **Organização Geral:** Barra superior unificada, **Configurações** com menu lateral e busca global (`Ctrl+K`), **Mensagens assistidas** (sem envio automático), tela inicial animada exclusiva do 3Sol, selo de não lidas ignorando arquivadas e janelas fixáveis no topo.

### 🚧 Em Desenvolvimento (WIP / Pode Ficar Pronto em Breve)
- **Criador de Figurinhas com Som (WIP):** Ferramenta já utilizável em *Ferramentas* para importar imagem/GIF/WebP/vídeo curto/áudio/microfone, editar `512×512`, exportar WebP/PNG/MP4/`.opus` e gerenciar biblioteca local, em acabamento contínuo para futuras melhorias.
- **Ganho de Zaps/moedas por mensagem enviada & gatilho *"Então é Natal"* (WIP):** Em validação final junto às mudanças recentes do DOM do WhatsApp Web; pode ficar pronto em breve. **Enquanto isso, você já recebe Zaps e moedas normalmente pelos check-ins e participação nos eventos!**

---

## ☀️ Atualização Anterior (`v3.7.2`) — Bad Sun & *Voices of the Void*

- **🌌 Paralaxe em Camadas no Chat + Censura Travada com o Sol:** Fundo, silhuetas e Sol agora reagem com profundidades diferentes ao movimento do mouse, mantendo a censura pixel a pixel alinhada ao Sol e acima de todas as camadas (`z-index: 999999`).
- **🔤 Glitch de Textos dentro do WhatsApp Web:** Efeito proporcional de troca rápida e deformação visual de caracteres estendido também às conversas, contatos e menus do WhatsApp Web (preservando a caixa de digitação).
- **🔊 Segurança de Áudio ao Abrir Tampa / Reiniciar & Reverb Geral:**
  - `Meta Paranoia` (loop) e `Sirene` (1× por abertura do app no dia 24) recuperam automaticamente via `powerMonitor` (`resume`/`unlock-screen`), `focus` e watchdog de suspensão.
  - Reverb de bunker aplicado a áudios do WhatsApp (`<audio>`/`<video>`), notificações (`votv_email.ogg` obrigatório no Bad Sun), cliques em chaves/botões (`votv_flashlight.ogg`) e efeitos especiais VotV (`pcStartup`/`pcShutdown`, `turnon`/`turnoff`) — mantendo Meta Paranoia e Sirene sem reverb.
- **🔒 Trava do Dia 24 & Easter Egg `powerDown`:** No dia 24 não é possível desligar o evento (a chave retorna sozinha); abrir contatos configurados localmente em `easter-egg-contacts.json` (arquivo opcional na pasta de dados do usuário, fora do repositório) dispara o som `powerDown`.
- **🎵 Créditos de Áudios Públicos:** Efeitos sonoros e clipes sazonais/easter-eggs obtidos do acervo público **MyInstants** e efeitos *Voices of the Void* — todos empacotados apenas para uso recreativo offline no cliente.

---

## 🛠️ Correção Definitiva de Figurinhas & Miniaturas do YouTube da Versão 3.7.1 (`v3.7.1`)

- **🕵️ Causa-Raiz Descoberta para Figurinhas com Falha de Download (HTTP 400 `invalid-header`):**
  - O nome de exibição `WhatsApp 3 Sol Finally Tests Versão 3.7` (caractere não-ASCII `ã` em **`Versão`**) fazia o Electron gerar `app.userAgentFallback` contendo `WhatsApp3SolFinallyTestsVersão3.x/34.5.8`. Service Workers e Web Workers do WhatsApp Web usavam esse fallback em downloads CDN `.enc`, recebendo **`HTTP 400 invalid-header`** dos proxies da Meta.
  - Definido `app.userAgentFallback = getChromeUserAgent()` antes de `app.whenReady()` e adicionado `enforceAsciiUserAgentOnSession()` em todas as sessões (`defaultSession`, contas e IA) para garantir cabeçalho `User-Agent` 100% ASCII do Chrome em janelas, Service Workers e Web Workers.
- **⚡ Acelerador & Recuperação de Miniaturas de Links (YouTube, Spotify e Externos):**
  - O `WAWebLinkPreviewChatAction.getLinkPreview` aguardava até 9–10s pelo celular principal e caía no card vazio (`www.youtube.com`) quando o aparelho demorava a responder.
  - Agora, após `900ms` sem resposta rica do celular (ou em fallback mínimo), o preload aciona em paralelo `WAWebMexFetchPlaintextLinkPreviewJob.mexFetchPlaintextLinkPreview` para entregar título, descrição e miniatura HD instantaneamente sem afetar figurinhas.

---

## 🛠️ Correção de Hook CDN & Preconnect da Versão 3.7 (`v3.7.0`)

- **🖼️ Correção do Hook `fetch` + Retry Real para Mídia CDN & Previews:**
  - Corrigido o erro de sintaxe no template literal do interceptor `window.fetch` em `whatsappPreload.ts` (que impedia a execução do retry automático de mídia e do hook de clipboard em `v3.67`), agora validado por AST em teste unitário (`vm.Script`).
  - Retry automático com backoff (`250ms`, `850ms`) para downloads CDN em `.whatsapp.net`, `.fbcdn.net`, `.ytimg.com` e `.scdn.co`.
  - Mantido HTTP/3 QUIC ativo e re-ativado o `preconnect` imediato de YouTube & Spotify (`2` sockets + `<link rel="preconnect">`) mantendo `mmg.whatsapp.net` fora do `preconnect` ocioso para não derrubar downloads de figurinhas animadas, além de permissões `persistent-storage`/`storage-access` liberadas na sessão.

---

## 🛠️ Correções Anteriores (v3.67 / v3.6 / v3.5) (`v3.6.7`)

- **🖼️ Fim das Falhas com Botão de Download em Figurinhas Maiores:**
  - Desativado `HTTP/3 QUIC` (`--disable-quic`) para que downloads de figurinhas animadas em `mmg.whatsapp.net` / `*.fna.whatsapp.net` trafeguem exclusivamente em **HTTP/2 TLS** estável sem quedas UDP.
  - Removido o `preconnect` agressivo na inicialização (`mmg.whatsapp.net` / `web.whatsapp.com` + 8 sockets de previews), passando a aquecer apenas **1 socket por host do YouTube/Spotify após o carregamento do WhatsApp Web (`did-finish-load`)**, preservando miniaturas rápidas de links sem conflitar com o pool de figurinhas.
  - Limpeza única do cache HTTP corrompido de versões anteriores (`ses.clearCache()` sem afetar login/conversas) e retry automático seguro para requisições `fetch` de mídia CDN do WhatsApp em quedas transitórias.

---

## 🛠️ Correções Anteriores (v3.6 / v3.5) (`v3.6.0`)

- **🖼️ Correção do Carregamento de Figurinhas nos Chats:**
  - Corrigida a rotina `triggerAvatarAndImageRecovery()` ao focar/redimensionar/restaurar a janela para **nunca resetar URLs `blob:`** nem imagens/figurinhas em carregamento dentro dos chats (`#main [data-testid="msg-container"]`).
  - Removidas flags restritivas de GPU/cache/processos (`enable-zero-copy`, `renderer-process-limit=4` e limite de cache de 50 MB -> 256 MB) que podiam descartar bitmaps WebP e caches do Service Worker, alinhando o `User-Agent` ao motor Chromium nativo com preconnect em `mmg.whatsapp.net`.

---

## 🔥 Novidades Anteriores (v3.5) (`v3.5.0`)

- **☀️ Evento Bad Sun Aprimorado (Flicker Suave, Áudios Oficiais & Falhas nos Menus):**
  - Opacidade reduzida do piscamento (`0.01`–`0.085`) para manter o clima temático de fogo sem atrapalhar a leitura das mensagens.
  - No **dia 24**, ao abrir o WhatsApp 3 Sol pela primeira vez com o evento ativo, toca automaticamente o alarme **Siren** (1 vez naquele dia, até finalizar) junto com **Meta Paranoia** em loop contínuo enquanto o tema estiver ativo.
  - **Textos de Menu com Falhas Proporcionais:** ~12 palavras aleatórias nos menus da interface piscam rapidamente trocando letras proporcionalmente (`olá` → 1 letra, palavras longas → 3–5 letras) mantendo a legibilidade, com esticamento, ampliação, preto e inversão de cor, restaurando tudo ao desativar o efeito.
- **🔔 Notificações Clicáveis Direto na Conversa:**
  - Retenção segura das instâncias de `Notification` no Windows + parsing inteligente de títulos de grupos, contatos, contadores `(N)` e `tag` JID, restaurando/focando a janela, trocando para a conta correta e abrindo exatamente a conversa da notificação clicada.
- **🎞️ Exportação de GIF em Alta Qualidade:**
  - Nova quantização adaptativa de paleta por **Median-Cut (255 cores por arquivo)** com dithering ordenado **Bayer 4×4** e resolução elevada para até **480px**, eliminando granulados e faixas de cor ao baixar GIFs e figurinhas animadas.

---

## 🔥 Destaques Anteriores (v3.4)

- **☀️ Correção Completa do Bad Sun (Layout & Flicker de Fogo):**
  - Movido o filtro de cor para `#app` e ancorado o quadrado de censura como camada `position: fixed` diretamente em `document.body` apenas quando uma conversa está aberta (`#main`). Isso elimina totalmente os deslocamentos para cima ao reiniciar, atualizar abas ou abrir Status/Comunidades, e o quadrado nunca cresce nem sai da posição.
  - Efeito de luz/sombra de fogo acelerado (`~1.35s` orgânico) cobrindo a **tela inteira** de maneira uniforme em vez de apenas as bordas.
- **🎞️ Exportação Real de GIFs & Figurinhas Animadas em Vídeo:**
  - Figurinhas animadas (`.webp` animado) agora têm todos os quadros decodificados via `ImageDecoder` ao exportar em **MP4**, **WebM** ou **GIF**, eliminando arquivos congelados em 1 frame.
  - GIFs do WhatsApp (streams `<video>`) agora usam seek quadro-a-quadro sem taint CORS e compressão em base64 compacto para salvar corretamente em **`.gif`** além de `.mp4` e `.webm`.
- **🎵 Spotify UTF-8 (`ç`, `ã`, `ó`) & Link Direto da Faixa:**
  - Leitura da janela do Spotify em UTF-8 puro (`Get-Process MainWindowTitle`), corrigindo acentos corrompidos (`Modão`, `Coração`, etc.) e permitindo resolver links diretos `https://open.spotify.com/track/...` corretamente.
- **🎤 Efeitos de Microfone ao Vivo Aprimorados:**
  - Novo processador OLA com pré-amplificador e compressor para **Voz de Esquilo**, **Voz de Monstro** e **Onda Lenta**, filtro **Wah-Wah** ressonante, **Rádio/Telefone** e **Megafone** nítidos, e **Áudio 8D** com phaser giratório + reverberação espacial audível mesmo em gravações PTT do WhatsApp.

---

## 🛠️ Desenvolvimento & Build (Windows)

```bash
npm install
npm run lint
npm test
npm run pack:all
```

> Desenvolvido por **Douglas da Cunha Zanetti (Doguinha)** — Versão 3.7 (`3.7.0`).
