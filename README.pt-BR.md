# Antigravity Jellyfish Blue

Tema escuro de fundo do mar para o **Google Antigravity**, com paleta, cores de sintaxe e dois papéis de parede animados com águas-vivas luminosas.

[English (README.md)](README.md)

![Prévia do Antigravity Jellyfish Blue](docs/preview.gif)

[![A interface do Antigravity com o tema: tela inicial, uma conversa e Plug-ins](docs/interface.gif)](docs/demo.mp4)

[Veja o mesmo passeio em vídeo, com mais nitidez (MP4)](docs/demo.mp4). Foi gravado no app real; só as esperas foram cortadas.

## Movimento

- **Tela inicial**: 21 águas-vivas em profundidades diferentes, cada uma com seu comportamento. Umas ficam paradas, outras sobem até sair da tela e voltam por baixo, outras descansam e afundam antes de nadar de novo, e outras passeiam.
- **O nado** segue um animal real. A batida do sino usa tempos medidos quadro a quadro em [um vídeo de uma água-viva-da-lua](https://commons.wikimedia.org/wiki/File:Aurelia_labiata_swimming.webm). Os braços acompanham o sino em uma onda modelada a partir do mesmo vídeo.
- **Luz e água**: os feixes de luz clareiam e escurecem, faíscas piscam e partículas afundam.
- **Conversa**: as águas-vivas ficam nas laterais, e a coluna de leitura continua escura e calma. A opacidade do papel de parede é 0,8.
- **Movimento reduzido**: a animação pausa quando essa opção está ligada no sistema.

A [interface de temas do app](https://antigravity.google/docs/themes/) carrega a paleta, as cores de sintaxe e os papéis de parede. Eles são apenas SVG e CSS, sem scripts nem filtros.

## Instalação

Requer o Antigravity App 2.42.0 ou mais recente.

### Instalar pelo agente do Antigravity (recomendado)

Cole este pedido no Antigravity:

```text
Instale o tema Antigravity Jellyfish Blue de https://github.com/dellanio/antigravity-jellyfish-blue seguindo as instruções do README.
```

O agente segue os passos de [Instructions for AI Agents](README.md#instructions-for-ai-agents), no README em inglês.

### Instalação manual

Clone este repositório na pasta global de plugins do Antigravity. O nome da pasta precisa ser `antigravity-jellyfish-blue`:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/dellanio/antigravity-jellyfish-blue.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-jellyfish-blue"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/dellanio/antigravity-jellyfish-blue.git ~/.gemini/config/plugins/antigravity-jellyfish-blue
  ```

### Aplicar o tema

1. Abra **Plug-ins > Instalados** no Antigravity e confira se o **Jellyfish Blue** está ativado.
2. Abra a página do plugin e clique em **Aplicar** na parte de temas (ou escolha **Antigravity Jellyfish Blue** na predefinição de aparência, em **Configurações**).
3. Abra uma **Nova conversa** para ver o papel de parede animado.
4. Para voltar, escolha a predefinição padrão no mesmo lugar.

## Build e testes

Não há etapa de build. O Antigravity carrega `plugin.json`, `themes/antigravity-jellyfish-blue.json` e os SVGs direto da pasta do plugin.

Verifique o manifesto e os SVGs com Python 3, na raiz do repositório:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-jellyfish-blue.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

Se você tiver a CLI do Antigravity instalada:

```sh
agy plugin validate . --strict
```

O [validador de plugins](https://antigravity.google/docs/build-plugins/) confere a descoberta e os metadados do plugin.

## Limitações

- O tema muda só as cores e os papéis de parede. Ele não altera o layout nem o comportamento do app.
- Cada água-viva repete o próprio trajeto depois de um tempo, porque papéis de parede de temas não podem executar scripts.
- Janelas estreitas cortam as laterais dos papéis de parede, que mantêm a proporção em vez de esticar.
- Alguns visualizadores de imagem mostram só um quadro parado dos SVGs.
- A animação roda o tempo todo enquanto o papel de parede está visível e por isso usa um pouco de CPU. Ligue o movimento reduzido no sistema para pausá-la.

## Privacidade e segurança

O tema não coleta dados pessoais nem faz requisições de rede. Veja [PRIVACY.md](PRIVACY.md) para os detalhes e [SECURITY.md](SECURITY.md) para relatar um problema de segurança de forma privada.

## Paleta

| Uso | Hex |
| --- | --- |
| Fundo | `#03101f` |
| Barra lateral | `#04142a` |
| Cartão / campo de mensagem | `#0a2340` |
| Texto | `#e9f6ff` |
| Primária | `#6fdcff` |
| Código | `#a8e9ff` |
| Palavra-chave | `#b9b4ff` |
| String | `#7ff0d6` |

## Licença

[MIT](LICENSE)
