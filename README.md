# ᛏ NORDIC ROCK FM

> *"O espírito do Rock & do Norte ao vivo"*

Web rádio independente transmitindo rock e som pesado ao vivo, com player HTML5, mural interativo em tempo real e área de apoio via PIX.

---

## Funcionalidades

* **Player ao vivo (128kbps MP3):** Reprodução contínua via ponto de montagem `/nordicfm.mp3`, com seletor rápido (**Stream URL**) para atualizar o link do stream na hora sem precisar recarregar a página.
* **Mural & Pedidos ao vivo:** Envio de recados e pedidos de músicas em tempo real (nome, cidade/estado e mensagem) alimentado pelo **Firebase Realtime Database**.
* **Apoie a Rádio (PIX):** Card lateral com QR Code e chave PIX para ajudar a manter a transmissão no ar.
* **Visual temático escuro:** Layout responsivo com estética nórdica/obsidiana que se adapta ao computador e ao celular.

---

## Como funciona a transmissão

1. **Áudio e transmissor (Mix / BUTT):** O áudio é enviado para o servidor local na porta `8000` no ponto de montagem `/nordicfm.mp3`.
2. **Servidor de streaming (Icecast 2.5.0):** Recebe o fluxo de áudio na porta `8000` e disponibiliza para reprodução.
3. **Túnel público (Cloudflare Tunnel / `cloudflared`):** Expõe a porta local `8000` com um endereço público temporário `*.trycloudflare.com`.
4. **Site (GitHub Pages):** Hospeda o `index.html` e conecta ao stream e ao mural do Firebase.

---

## Como colocar a rádio no ar

1. Abra o seu programa de som/mixagem e o **BUTT** configurado para a porta `8000` e o mount `/nordicfm.mp3`.
2. Abra o **Icecast** e mantenha a janela aberta. Em seguida, conecte a transmissão no **BUTT**.
3. Abra o **Prompt de Comando (`cmd`)** e rode o túnel apontando para o IP local do PC na porta `8000`:
   ```cmd
   cloudflared tunnel --url http://SEU_IP_LOCAL:8000
