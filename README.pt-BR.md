<p align="center"><a href="README.md"><img src="assets/tabmix/lang-en.svg" alt="English"></a> <a href="README.pt-BR.md"><img src="assets/tabmix/lang-pt-active.svg" alt="Português"></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tabmix/header-dark.svg">
    <img src="assets/tabmix/header-light.svg" alt="TabMix — Browser audio · Manifest V3" width="100%">
  </picture>
</p>

<p align="center"><strong>Música e voz, no mesmo fluxo de áudio.</strong></p>
<p align="center">Uma extensão para Edge que mistura a música da guia selecionada com seu microfone, usando um dispositivo de áudio virtual para enviar o resultado à chamada.</p>

<p align="center"><a href="https://github.com/danielricartealmeida/TabMix/releases/latest"><img src="assets/tabmix/download-pt.svg" alt="Baixar a versão estável v1.0.0" width="275"></a></p>

<p align="center">Acesse Assets na página da release para baixar o ZIP da extensão. Instalação manual no Edge; driver de áudio virtual separado.</p>

<p align="center"><img src="assets/tabmix/javascript.svg" alt="JavaScript" height="28"> <img src="assets/tabmix/html.svg" alt="HTML" height="28"> <img src="assets/tabmix/edge.svg" alt="Edge" height="28"> <img src="assets/tabmix/mv3.svg" alt="Manifest V3" height="28"> <img src="assets/tabmix/windows.svg" alt="Windows" height="28"></p>

## ✨ Funcionalidades

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-capture.svg" alt="" width="43"><br><strong>Captura seletiva</strong><br>Somente a guia escolhida, inclusive em segundo plano. A captura continua após fechar o painel.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-mix.svg" alt="" width="43"><br><strong>Controle da mistura</strong><br>Volumes independentes de voz, música, retorno e saída geral. Mutes individuais e ducking opcional de cerca de 12 dB.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-headphones.svg" alt="" width="43"><br><strong>Retorno independente</strong><br>Ouça a música nos fones sem ouvir a própria voz. O mute da música enviada não silencia o retorno.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
    <td width="50%" align="center" valign="middle"><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"><br><img src="assets/tabmix/feature-signal.svg" alt="" width="43"><br><strong>Interface e controle</strong><br>Temas claro, escuro e automático, medidores de pico, compressor e preferências salvas localmente.<br><img src="assets/tabmix/card-width.svg" alt="" width="400" height="1"></td>
  </tr>
</table>

<p align="center">Sem servidor, dependências npm ou aplicativo adicional do TabMix.</p>

## 🎧 Como o áudio funciona

<p align="center"><img src="assets/tabmix/routing-pt.svg" alt="Guia e microfone entram no TabMix; apenas música vai aos fones; a mistura vai ao Discord pelo cabo virtual." width="100%"></p>

O TabMix envia a música e a voz ao cabo virtual. O Discord recebe essa mistura como uma única entrada; o retorno pessoal da música é independente. O driver não acompanha a extensão.

## 🚀 Instalação e uso

<details>
<summary><strong>1. Instalar o cabo de áudio virtual</strong></summary>

O TabMix mistura o áudio, mas não instala nem cria um driver de microfone no Windows. Então, para o Discord desktop receber a mistura, instale um cabo virtual compatível, como o [VB-CABLE, do fabricante](https://vb-audio.com/Cable/). Baixe do fabricante, extraia o ZIP, execute o instalador adequado ao seu Windows como administrador e reinicie conforme as instruções do fabricante.

O driver não está incluído neste projeto. Se você já usa outro dispositivo virtual, pode selecioná-lo no lugar do VB-CABLE.

| Onde | Dispositivo |
| --- | --- |
| TabMix → Microphone (Microfone) | Seu microfone físico |
| TabMix → Send mix to (Enviar mistura para) | CABLE Input (VB-Audio Virtual Cable) |
| TabMix → Listen to music on (Ouvir música em) | Seu fone físico |
| Discord → Dispositivo de entrada | CABLE Output (VB-Audio Virtual Cable) |
| Discord → Dispositivo de saída | Seu fone físico |

Os nomes Input/Output são do cabo: o mixer envia à entrada dele e o Discord recebe pela saída dele. **Não escolha CABLE Output como microfone do próprio TabMix**, pois isso cria realimentação. Não direcione a saída do Discord para o cabo nem torne o cabo a saída padrão do Windows: as vozes da call poderiam voltar para a chamada.

</details>
<details>
<summary><strong>2. Carregar a extensão no Edge</strong></summary>

1. Baixe o ZIP publicado na release ou o código-fonte do repositório. Extraia para uma pasta fixa.
2. Abra `edge://extensions`.
3. Ative **Modo do desenvolvedor**.
4. Clique em **Carregar sem compactação** e selecione a pasta que contém diretamente o arquivo `manifest.json` (no código-fonte, é a pasta **extension**).
5. Fixe o TabMix na barra de extensões.
6. Abra o painel e clique em **Authorize microphone and configure** (Autorizar microfone e configurar).
7. Na página aberta, clique em **Authorize microphone** (Autorizar microfone) e permita o acesso solicitado pelo Edge.
8. Escolha seu microfone, **CABLE Input** para a mistura e seu fone para o retorno. As escolhas são salvas automaticamente.

É necessário um Edge atual com `tabCapture`, `offscreen` e seleção de dispositivo de saída. O projeto usa o modelo de captura de stream pelo service worker disponível no Chromium 116+. A compatibilidade real deve ser confirmada no Edge instalado.

</details>
<details>
<summary><strong>3. Colocar a música na chamada</strong></summary>

1. Abra o YouTube Music, escolha a playlist e dê play.
2. **Nessa mesma guia**, clique no ícone do TabMix e depois em **Capture this tab + voice**.
3. Confira o indicador **LIVE**, o nome da guia e os medidores.
4. No Discord, escolha **CABLE Output** como entrada.
5. Faça um teste com outra pessoa e comece com a música baixa. Os valores iniciais são voz 70%, música 15%, retorno 50% e saída 80%.
6. Feche o painel normalmente. A captura continua até você clicar em **Stop** (Parar), fechar a guia ou encerrar o navegador.

Para trocar de guia ou dispositivo, pare e inicie novamente. Ao recarregar a extensão em `edge://extensions`, a captura é encerrada e precisa ser iniciada de novo. Reabrir o navegador não inicia gravação automaticamente.

O Edge interrompe a reprodução normal de uma guia capturada. Por isso o TabMix oferece retorno próprio da música. Deixe o retorno ativado para continuar ouvindo; sem retorno, somente a mistura vai à saída escolhida. O volume do retorno é independente do volume da música enviada ao Discord.

Ao perder uma trilha de áudio, a sessão também é encerrada.

</details>
**Já utiliza o TabMix?** Confira o [guia de atualização](UPDATING.md) para preservar suas configurações.

## 📚 Informações adicionais

<details>
<summary><strong>🛠️ Ajustes e diagnóstico</strong></summary>

- **O Discord corta a música:** desative a supressão de ruído/Krisp, altere o perfil de entrada para “Estúdio”, desative o controle automático de ganho e o cancelamento de eco do Discord para essa entrada. Ajuste a sensibilidade manual e use fones.
- **Sem som no fone:** confirme Retorno ativado e escolha o fone físico explicitamente. Pare antes de mudar o destino.
- **Microfone não aparece:** use a página de configuração para autorizar, confira a permissão de microfone no Windows/Edge e clique em Atualizar dispositivos.
- **CABLE Input não aparece:** confirme a instalação do driver e reinicie o navegador/Windows conforme o fabricante orienta.
- **Voz repetida/eco:** confira a tabela de roteamento. Não use a função Ouvir este dispositivo do Windows no cabo e não capture uma guia contendo a própria call.
- **Som distorcido:** reduza os canais e a saída geral. O compressor reduz picos, mas não é um limitador brickwall.
- **O mute do Discord silencia tudo:** esperado, porque música e voz chegam a ele como uma única entrada. Para silenciar apenas a voz, use o mute do microfone no TabMix.
- **Dispositivo USB/Bluetooth desconectou:** pare, atualize os dispositivos, selecione novamente e inicie. Mudanças no perfil Bluetooth podem reduzir a qualidade ou invalidar a seleção anterior.
- **Música sumiu após fechar a guia:** esperado; a captura pertence àquela guia. Abra outra e inicie nela.

</details>
<details>
<summary><strong>🔒 Privacidade e limites</strong></summary>

Não há analytics, serviço remoto, scripts externos ou upload do áudio pelo TabMix. A extensão envia áudio apenas aos dispositivos escolhidos; o Discord transmite o que receber quando você entrar em uma chamada. As permissões são `tabCapture`, `offscreen`, `storage` e `activeTab`. Dispositivos e volumes ficam no armazenamento local da extensão.

O projeto não cria um microfone virtual próprio, não inclui driver, não oferece isolamento entre participantes e não muda as configurações do Discord automaticamente. Conteúdo protegido pode não permitir captura. A qualidade final também depende do processamento do Discord, da rede e do microfone.

O ducking usa um limiar de energia fixo: ruídos ou microfones com volume baixo podem exigir calibração futura.

</details>
<details>
<summary><strong>🧪 Desenvolvimento e validação</strong></summary>

Sem etapa de build. Edite os arquivos e clique em Recarregar na página de extensões.

```powershell
node --test tests/engine.test.cjs
```

Os testes executam o motor com dispositivos/Web Audio simulados. Eles cobrem roteamento sem retorno de voz, encerramento e liberação de trilhas, falhas de permissão, saída inválida e fechamento da guia capturada. Eles não substituem um teste físico de áudio nem medem latência ou qualidade sonora.

Arquivos: `background.js` coordena a captura; `offscreen.js` mantém o grafo de áudio; `popup.*` implementa controles e configuração; `style.css` contém a apresentação.

Checklist de validação física:

- [ ] Música e microfone chegam juntos à entrada de teste do Discord.
- [ ] Som de outra guia e saída do Discord não entram na mistura.
- [ ] Volume, mute e ducking funcionam sem interromper a música.
- [ ] Retorno chega aos fones sem voz e com volume independente.
- [ ] Fechar o painel mantém a captura.
- [ ] Parar, fechar a guia e desconectar o microfone liberam a sessão.
- [ ] Não há erros do service worker ou documento offscreen em `edge://extensions`.

</details>
<details>
<summary><strong>🔗 Referências oficiais</strong></summary>

- [APIs suportadas pelo Microsoft Edge](https://learn.microsoft.com/microsoft-edge/extensions/developer-guide/api-support)
- [tabCapture e preservação da reprodução local](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)
- [Documentos offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
- [VB-CABLE](https://vb-audio.com/Cable/)

</details>

---

Projeto pessoal de [Daniel Ricarte Almeida](https://github.com/danielricartealmeida), desenvolvido para integrar música e voz em chamadas.
