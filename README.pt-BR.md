<div align="center">

<img src="icon.png" width="96" alt="Ícone do Spectra Wobble" />

# Spectra Wobble

**Efeitos de janela para o Windows 11 — janelas gelatinosas, genie, avião de papel, queimar, vidro quebrado e muito mais.**
**Feito em Rust. Ultra-leve. Sem injeção. Sem DLLs em outros programas. Sem alterar arquivos do sistema.**

[⬇ Baixar o instalador mais recente](../../releases/latest) · [🇺🇸 Read in English](README.md) · [🐞 Relatar um problema](../../issues)

<!-- ⚠️ SUBSTITUA PELOS SEUS GIFS: Arrastar com wobbly, minimizar com genie e fechar com vidro vendem o app em 5 segundos. -->
<!-- <img src="demo-wobble.gif" width="400" alt="Efeito Wobbly" /> <img src="demo-shatter.gif" width="400" alt="Efeito Vidro Quebrado" /> -->

</div>

---

## O que é?

O Spectra Wobble dá às suas janelas o tipo de animação que você talvez conheça do KDE Plasma, do macOS e do Compiz: elas balançam como gelatina quando você arrasta, se dobram num avião de papel ao minimizar, trincam como vidro ao fechar, e muito mais.

Ele roda como um aplicativo comum e leve na bandeja do sistema. Tudo é desenhado na GPU (Direct3D 11 + DirectComposition) numa janela transparente própria, por cima das suas janelas reais.

## 🚀 Por que usar o Spectra Wobble? (Destaques)

*   **Ultra-Leve e Rápido:** Escrito 100% do zero em **Rust**. Consome apenas **~23 MB de RAM** e quase **0% de CPU** em idle (diferente de concorrentes que usam mais de 1 GB).
*   **Fluidez Absurda (Preparado para 360Hz):** Zero travamentos. As animações são incrivelmente fluidas e sincronizam perfeitamente com monitores de alta taxa de atualização, chegando até a 360Hz.
*   **Seguro para Anti-Cheats:** Como não injeta DLLs nem modifica processos do sistema, é **100% seguro para rodar junto com jogos** que usam anti-cheat rigoroso (como Vanguard, Easy Anti-Cheat, etc.).
*   **Customização Profunda:** Ajuste a física de cada efeito com sliders de precisão (dureza, amortecimento, ondas, etc.) e salve seus próprios presets.
*   **Mágica Multi-Monitor:** Arraste uma janela no Monitor 2 e clique em minimizar no Monitor 1. O app calcula a rota e voa com a janela até o ícone correto na barra de tarefas do monitor certo.

## O que o torna diferente

A maioria das ferramentas que mudam a animação das janelas do Windows funciona **injetando código no Explorer, no DWM ou em outros programas**, ou alterando componentes do sistema. Isso é poderoso, mas também frágil e invasivo.

O Spectra Wobble segue outro caminho:

- **Não injeta nada.** Nenhuma DLL é carregada em outros processos, nenhuma thread remota, nenhuma escrita na memória de outros programas.
- **Não mexe no Explorer nem no DWM** e não altera arquivos do sistema, drivers ou serviços.
- **Desenha tudo por conta própria.** Ele tira uma foto da janela e anima essa foto numa overlay própria, usando apenas APIs públicas e documentadas do Windows (Windows Graphics Capture, DirectComposition, UI Automation, WinEvent hooks).
- **Sem acesso à rede.** O app nunca se conecta à internet. Os únicos links dentro dele (doações) apenas abrem o navegador.

### Feito para durar entre as atualizações do Windows

Como não engancha nem altera nada dentro do Windows e se apoia em APIs documentadas, o Spectra Wobble foi projetado para ser bem menos exposto a quebrar quando o Windows atualiza. Nenhuma ferramenta pode prometer que nunca vai quebrar, e alguns detalhes dependem de como o Windows se comporta — por exemplo, achar o botão exato do app na barra de tarefas para o efeito Genie é feito lendo a barra por UI Automation. Se isso mudar um dia, o efeito usa o centro da barra de tarefas em vez de falhar.

### Transparência sobre o que ele *faz*

Não injetar não significa ser invisível, então aqui está exatamente o que o app faz:

- Usa **hooks de baixo nível de mouse e teclado que rodam dentro do próprio processo** para perceber cliques nos botões da janela (fechar, minimizar, maximizar), duplo clique na barra de título e Alt+F4. O hook de teclado só reage ao **Alt+F4** e deixa passar todas as outras teclas. Nada é gravado nem guardado.
- **Tira uma foto da janela** (PrintWindow / Windows Graphics Capture) logo antes de um efeito tocar.
- Enquanto um efeito toca, a janela real fica **temporariamente quase transparente** (e a animação nativa do Windows para aquela janela é desligada), para que só a cópia animada apareça. Tudo volta ao normal quando o efeito termina e quando o app é encerrado.
- Lê os **botões da barra de tarefas** por UI Automation para saber para onde mandar uma janela minimizada.

## Efeitos

| Ação | Efeitos |
|---|---|
| **Arrastar** | Janelas gelatinosas (wobbly) · Cartão 3D (inclina com a velocidade) · Rastro fantasma · Ondulação ao soltar |
| **Minimizar** | Genie · Esmagar · Sucção em onda · Pulo (quica até o ícone da barra de tarefas) · Avião de papel |
| **Restaurar de minimizado** | Os mesmos cinco, tocando ao contrário a partir do ícone da barra de tarefas |
| **Maximizar / restaurar** | Expandir · Genie |
| **Abrir** | Pop · Surgir · Subir · Vidro remontando · Materializar (a poeira vira a janela) · Genie |
| **Fechar** | Explodir · Vidro quebrado (com som) · TV desligando · Desintegrar · Queimar · Derreter · Desvanecer · Deslizar |

Cada ação também pode ficar em **Nenhum**, mantendo a animação normal do Windows.

## Recursos

- **Conteúdo ao vivo ao arrastar e ao abrir** — a janela continua atualizando durante o efeito, em vez de congelar (vídeos continuam rodando perfeitamente).
- **Presets** — Spectra, macOS, KDE Plasma, Gelatina, Rápido e discreto, Exagerado, Tudo desligado — e os seus próprios presets salvos.
- **Ajuste fino de cada efeito** — duração, intensidade, física (dureza, ondas, amortecimento), trincas do vidro, tamanho dos grãos de poeira, fogo e faíscas, altura e quiques do pulo, e mais.
- **Som nos efeitos de vidro** (pode ser desligado, com controle de volume e botão de teste).
- **Alvo inteligente** — os efeitos de minimizar e restaurar chegam ao botão real do app na barra de tarefas, no monitor certo e com a barra em qualquer borda.
- **Funciona com** cliques nos botões da barra de título, duplo clique na barra de título e Alt+F4.
- **Lista de apps ignorados** — deixe qualquer programa de fora dos efeitos.
- **Vários monitores e telas de alta resolução (DPI).**
- **Sombra e borda colorida do Windows** são reproduzidas durante os efeitos (opcional).
- **Interface em português e inglês** (automática ou à sua escolha), menu na bandeja, início automático opcional com o Windows.
- As configurações ficam em texto simples (`%APPDATA%\SpectraWobble\config.ini`).

## Instalação

1. Baixe o `SpectraWobble_Setup_x.y.z.exe` na página de [**Releases**](../../releases/latest).
2. Execute e siga o assistente (em português ou inglês, conforme o seu Windows).
3. Clique com o botão direito no ícone da bandeja para abrir o menu, ou clique nele para abrir as **Configurações**.

O instalador só coloca o programa, o ícone e os arquivos de licença em `Arquivos de Programas`, cria atalhos no Menu Iniciar e uma entrada em *Aplicativos instalados*. Sem drivers, sem serviços. Para desinstalar, use *Configurações → Aplicativos* e escolha se quer manter as suas configurações.

> **Windows SmartScreen:** o instalador ainda não tem assinatura de código, então o Windows pode mostrar *"O Windows protegeu o seu computador"*. Clique em **Mais informações → Executar assim mesmo**. Você pode conferir o arquivo com o **SHA-256** publicado em cada release.

**SHA-256:** veja as notas da release.

## Requisitos

- **Windows 11** (compilação 22000 ou superior), 64 bits. O Windows 10 não tem suporte oficial; o instalador vai avisar.
- Uma GPU compatível com Direct3D 11 (qualquer PC recente).
- Apps abertos **como administrador** só recebem efeitos se o Spectra Wobble também for aberto como administrador.

## Limitações conhecidas

- Alguns efeitos só disparam nas ações que o app consegue ver: cliques nos botões da janela, duplo clique na barra de título e Alt+F4. Atalhos de teclado como Win+Seta mantêm a animação normal do Windows.
- Apps da Microsoft Store (UWP), como a Calculadora, não recebem o efeito de **Abrir**; os outros efeitos funcionam.
- Enquanto um efeito de Abrir toca, a área atrás da janela nova fica congelada por cerca de um segundo.
- Arrastar uma janela para um layout de encaixe (snap) ou redimensioná-la cancela o efeito de arrastar.
- Janelas em tela cheia (jogos, máquinas virtuais, área de trabalho remota) são deixadas de lado de propósito no tratamento do Alt+F4 e no efeito de Abrir.

## Feedback

Esta é uma versão pública inicial e o seu feedback vale ouro. Ao [abrir uma issue](../../issues), conte:

- A versão do Spectra Wobble (Configurações → Sobre) e a versão do Windows
- A sua GPU, quantos monitores você tem e a escala da tela (100%, 125%, 150%…)
- Qual efeito e qual programa estavam envolvidos
- O que você esperava e o que aconteceu (uma gravação de tela curta ajuda muito)
- **Se possível, anexe o seu arquivo `config.ini` (localizado em `%APPDATA%\SpectraWobble\`). Isso me ajuda a reproduzir a física exata que você estava usando.**

## Apoie o projeto

O Spectra Wobble é gratuito. Se você gostou, pode apoiar o desenvolvimento:

- [Pix (LivePix)](https://livepix.gg/sergiotech)
- [PayPal](https://www.paypal.com/donate/?business=spectra.sergiotech%40gmail.com&no_recurring=0&currency_code=USD)

## Licença

O Spectra Wobble é um software proprietário, © 2026 Sergio Crivelin (Sergio Tech). Todos os direitos reservados. O código-fonte não é publicado. Você pode instalar e usar o programa para uso pessoal, como distribuído aqui — veja o [LICENSE.txt](LICENSE.txt). Ele inclui componentes de código aberto sob as suas próprias licenças — veja o [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Windows é marca registrada da Microsoft Corporation. O Spectra Wobble não tem afiliação nem aprovação da Microsoft.
