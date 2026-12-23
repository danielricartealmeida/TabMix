<p align="left">
  <a href="README.md"><img src="assets/english-badge.png" alt="English"></a>
  <a href="README.pt-BR.md"><img src="assets/portuguese-badge.png" alt="Português"></a>
</p>

# TabMix — música + voz

Versão 1.0.0 estável.

Uma extensão Manifest V3 captura **somente a guia em que você clicar**, mistura seu microfone e reproduz o resultado em um dispositivo de áudio virtual. Sem servidor, dependências npm ou aplicativo adicional do TabMix. Deixei 3 temas, um claro, um escuro e o automático (com preferência salva). Para atualizar sem perder as configurações, veja em [ATUALIZAR.md](ATUALIZAR.md).

## O que vem nesta versão

- Captura da guia escolhida pelo ícone da extensão; funciona com a guia em segundo plano.
- Seleção de microfone, saída da mistura e fone para retorno.
- Volumes independentes de microfone, música enviada, retorno e saída geral.
- Mute de voz e música enviados à chamada. O mute da música não silencia seu retorno pessoal.
- Ducking opcional: reduz a música em cerca de 12 dB durante a fala.
- Medidores de pico, compressor de saída para reduzir picos e ajustes salvos localmente.
- Captura continua ao fechar o painel; botão Parar encerra todas as trilhas e saídas.
- Ao fechar a guia capturada ou perder uma trilha, a sessão é encerrada.

## 1. Instalar a ponte para o Discord

O TabMix mistura o áudio, mas não instala nem cria um driver de microfone no Windows. Então, para o Discord desktop receber a mistura, instale um cabo virtual compatível, como o [VB-CABLE, do fabricante](https://vb-audio.com/Cable/). Baixe do fabricante, extraia o ZIP, execute o instalador adequado ao seu Windows como administrador e reinicie conforme as instruções do fabricante.

O driver não está incluído neste projeto. Se você já usa outro dispositivo virtual, pode selecioná-lo no lugar do VB-CABLE.

| Onde | Dispositivo |
| --- | --- |
| TabMix → Microfone | Seu microfone físico |
| TabMix → Enviar mistura para | CABLE Input (VB-Audio Virtual Cable) |
| TabMix → Ouvir música em | Seu fone físico |
| Discord → Dispositivo de entrada | CABLE Output (VB-Audio Virtual Cable) |
| Discord → Dispositivo de saída | Seu fone físico |

Os nomes Input/Output são do cabo: o mixer envia à entrada dele e o Discord recebe pela saída dele. **Não escolha CABLE Output como microfone do próprio TabMix**, pois isso cria realimentação. Não direcione a saída do Discord para o cabo nem torne o cabo a saída padrão do Windows: as vozes da call poderiam voltar para a chamada.

## 2. Carregar a extensão no Edge

1. Extraia este projeto para uma pasta fixa.
2. Abra `edge://extensions`.
3. Ative **Modo do desenvolvedor**.
4. Clique em **Carregar sem compactação** e selecione a pasta **extension**, onde está o `manifest.json`.
5. Fixe o TabMix na barra de extensões.
6. Abra o painel e clique em **Autorizar microfone e configurar**.
7. Na página aberta, clique em **Autorizar microfone** e permita o acesso solicitado pelo Edge.
8. Escolha seu microfone, **CABLE Input** para a mistura e seu fone para o retorno. As escolhas são salvas automaticamente.

É necessário um Edge atual com `tabCapture`, `offscreen` e seleção de dispositivo de saída. O projeto usa o modelo de captura de stream pelo service worker disponível no Chromium 116+. A compatibilidade real deve ser confirmada no Edge instalado.

## 3. Colocar a música na call

1. Abra o YouTube Music, escolha a playlist e dê play.
2. **Nessa mesma guia**, clique no ícone do TabMix e depois em **Capturar esta guia + voz**.
3. Confira o indicador **NO AR**, o nome da guia e os medidores.
4. No Discord, escolha **CABLE Output** como entrada.
5. Faça um teste com outra pessoa e comece com a música baixa. Os valores iniciais são voz 70%, música 15%, retorno 50% e saída 80%.
6. Feche o painel normalmente. A captura continua até você clicar em **Parar**, fechar a guia ou encerrar o navegador.

Para trocar de guia ou dispositivo, pare e inicie novamente. Ao recarregar a extensão em `edge://extensions`, a captura é encerrada e precisa ser iniciada de novo. Reabrir o navegador não inicia gravação automaticamente.

O Edge interrompe a reprodução normal de uma guia capturada. Por isso o TabMix oferece retorno próprio da música. Deixe o retorno ativado para continuar ouvindo; sem retorno, somente a mistura vai à saída escolhida. O volume do retorno é independente do volume da música enviada ao Discord.

## Ajustes e diagnóstico

- **O Discord corta a música:** desative a supressão de ruído/Krisp, altere o perfil de entrada para “Estúdio”, desative o controle automático de ganho e o cancelamento de eco do Discord para essa entrada. Ajuste a sensibilidade manual e use fones.
- **Sem som no fone:** confirme Retorno ativado e escolha o fone físico explicitamente. Pare antes de mudar o destino.
- **Microfone não aparece:** use a página de configuração para autorizar, confira a permissão de microfone no Windows/Edge e clique em Atualizar dispositivos.
- **CABLE Input não aparece:** confirme a instalação do driver e reinicie o navegador/Windows conforme o fabricante orienta.
- **Voz repetida/eco:** confira a tabela de roteamento. Não use a função Ouvir este dispositivo do Windows no cabo e não capture uma guia contendo a própria call.
- **Som distorcido:** reduza os canais e a saída geral. O compressor reduz picos, mas não é um limitador brickwall.
- **O mute do Discord silencia tudo:** esperado, porque música e voz chegam a ele como uma única entrada. Para silenciar apenas a voz, use o mute do microfone no TabMix.
- **Dispositivo USB/Bluetooth desconectou:** pare, atualize os dispositivos, selecione novamente e inicie.
- **Música sumiu após fechar a guia:** esperado; a captura pertence àquela guia. Abra outra e inicie nela.

## Privacidade e limites

Não há analytics, serviço remoto, scripts externos ou upload do áudio pelo TabMix. A extensão envia áudio apenas aos dispositivos escolhidos; o Discord transmite o que receber quando você entrar em uma chamada. As permissões são `tabCapture`, `offscreen`, `storage` e `activeTab`. Dispositivos e volumes ficam no armazenamento local da extensão.

O projeto não cria um microfone virtual próprio, não inclui driver, não oferece isolamento entre participantes e não muda as configurações do Discord automaticamente. Conteúdo protegido pode não permitir captura. A qualidade final também depende do processamento do Discord, da rede e do microfone.

## Desenvolvimento e validação

Sem etapa de build. Edite os arquivos e clique em Recarregar na página de extensões.

```powershell
node --test tests/engine.test.cjs
```

Os testes executam o motor com dispositivos/Web Audio simulados. Eles não substituem um teste físico de áudio nem medem latência ou qualidade sonora.

Arquivos: `background.js` coordena a captura; `offscreen.js` mantém o grafo de áudio; `popup.*` implementa controles e configuração; `style.css` contém a apresentação.

## Referências oficiais

- [APIs suportadas pelo Microsoft Edge](https://learn.microsoft.com/microsoft-edge/extensions/developer-guide/api-support)
- [tabCapture e preservação da reprodução local](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)
- [Documentos offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
- [VB-CABLE](https://vb-audio.com/Cable/)

Ícone personalizado aplicado na barra do navegador, na lista de extensões e no cabeçalho. Versão 0.2.1; áudio e permissões permanecem iguais.
