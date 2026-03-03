# FotoSocketIOS

## Sobre o projeto (pra que serve)

O **FotoSocketIOS** é um sistema simples que envia uma foto do **celular iOS** para um **notebook/computador** na mesma rede.

Ele é composto por:

- um **app iOS (SwiftUI)** que tira ou seleciona uma foto e envia pela rede;
- um **servidor Python** rodando no notebook, que recebe a imagem e salva em disco.

Para funcionar, é necessário:

- um **notebook/computador** rodando o servidor Python;
- um **iPhone ou simulator iOS** conectado na **mesma rede** (Wi‑Fi) do notebook.

---

## Funcionalidades

- Tirar uma foto com a câmera (ou escolher da galeria, no simulator).
- Enviar a foto para um endereço IP e porta configurados.
- Redimensionar a imagem antes do envio para ficar mais leve.
- Receber a imagem no servidor Python e salvar em uma pasta (`server/received/`).

---

## Estrutura da “página” (tela principal do app)

Na tela inicial do app iOS você encontra:

- **Campo IP do servidor** – endereço IP do notebook (ex.: `192.168.0.10`).
- **Campo Porta** – porta onde o servidor está escutando (padrão `5001`).
- **Botão “Tirar e Enviar”** – abre a câmera/galeria, captura a foto e já envia.
- **Pré-visualização da última imagem enviada**.
- **Mensagem de status** – mostra se o envio deu certo ou se ocorreu algum erro.

---

## Como compilar e executar

### 1. Servidor (notebook/computador)

Pré‑requisitos:

- Python 3 instalado.

Passos:

```bash
cd server
python3 -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
python server.py
```

O servidor ficará escutando em `0.0.0.0:5001` e salvará as imagens em `server/received/`.

### 2. App iOS

Pré‑requisitos:

- macOS com Xcode instalado.

Passos:

1. Abra `FotoSocketIOS/FotoSocketIOS.xcodeproj` no Xcode.
2. Selecione o target `FotoSocketIOS`.
3. Escolha um **dispositivo iOS** (iPhone real ou simulator).
4. Clique em **Run** para compilar e executar o app.

---

## Como usar o sistema (passo a passo)

1. **No notebook/computador**
   - Suba o servidor executando `python server.py` dentro da pasta `server`.
   - Descubra o IP da máquina (por exemplo, em Ajustes de Rede ou usando `ipconfig`/`ifconfig`).

2. **No iPhone / simulator**
   - Abra o app `FotoSocketIOS`.
   - Digite o **IP do notebook** no campo “IP do servidor”.
   - Digite a **porta** (padrão `5001`).
   - Toque em **“Tirar e Enviar”**, tire a foto ou escolha uma da galeria e confirme.

3. **Resultado**
   - O app envia a foto pela rede para o notebook.
   - O servidor salva a imagem em `server/received/`.
   - Você pode abrir os arquivos `.jpg` dessa pasta para visualizar as fotos recebidas.

Com isso, qualquer pessoa que abrir o repositório entende rapidamente **o que é**, **para que serve**, **como compilar** e **como usar** o sistema.
