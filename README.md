# SHIN KAGE CRIPTO

Rádio Tático Seguro com Criptografia End-to-End.

## Funcionalidades

- Botão grande **LIGAR / DESLIGAR** (conexão automática)
- PTT (Push To Talk) com confirmação visual forte
- **Seletor de Dispositivo de Áudio** (suporte nativo a fones/headsets Bluetooth - emparelhe primeiro nas configs do celular)
- Aquisição de microfone **on-demand** (resolve conflito que desliga áudio do celular)
- Criptografia E2E automática (WebRTC DTLS + SRTP)
- Funciona como PWA (instalável no celular)
- Interface minimalista e tática
- Pronto para operação em rede local / sem internet (hotspot WiFi + PeerJS self-hosted ou modo manual QR/texto)

## Como usar

### Modo Rápido (Local)

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/shin-kage-crypto.git
cd shin-kage-crypto

# Sirva com qualquer servidor estático
python -m http.server 8000
```

Acesse: `http://localhost:8000`

### Como PWA no Celular

1. Abra o link no Chrome/Safari do celular
2. Toque em **"Instalar no Celular"**
3. Confirme a instalação
4. O app aparecerá na tela inicial

## Estrutura do Projeto

```
shin-kage-crypto/
├── index.html      # Aplicação principal
├── manifest.json   # Configuração PWA
├── sw.js           # Service Worker (offline)
└── README.md
```

## Tecnologias

- WebRTC (PeerJS)
- Progressive Web App (PWA)
- Vanilla JavaScript + CSS

## Segurança

- Toda comunicação é criptografada end-to-end por padrão do WebRTC
- Não armazena dados sensíveis localmente

---

**Desenvolvido para operações táticas Shin Kage**

## Modo Tático Offline com QR Code (Implementado)

Fluxo completo de pareamento manual 100% offline foi adicionado:

### Como usar
1. Toque **LIGAR** → escolha **CANCELAR** no diálogo para entrar no Modo Tático Offline (QR).
2. Criador vê QR grande da OFERTA + botão Copiar (Base64).
3. Outro operador usa "Entrar em Canal Offline" (ou `window.joinOfflineChannel()` no console):
   - Escaneia o QR com câmera do app (jsQR embutido) **ou** cola texto.
4. Joiner gera QR da RESPOSTA.
5. Criador cola/escaneia a resposta.
6. WebRTC conecta via rede local (recomendado: hotspot WiFi criado por um dos celulares).

Tudo funciona com o seletor de Bluetooth, PTT on-demand, e criptografia nativa DTLS/SRTP.

---

## Operação Sem Internet / WiFi Local Tático (Campo)

O app agora suporta operação em cenários sem conectividade móvel/internet:

### Opção 1 - Hotspot WiFi + PeerJS Local (Recomendada para equipe)
1. Um operador cria um hotspot WiFi no celular ("SHIN-KAGE-TAC", senha forte).
2. Todos os outros conectam nesse hotspot e **desligam dados móveis**.
3. Ideal: Rode um servidor PeerJS local no mesmo WiFi (um notebook ou celular com Termux/Node.js rodando o peerjs server).
   - Ex: `npx peerjs --port 9000 --key shin-kage`
   - Altere o `new Peer(peerId, { host: 'IP_DO_SERVIDOR_LOCAL', port: 9000, path: '/' })` no código.
4. Use o app normalmente. O media (áudio) fluirá preferencialmente pela rede local (host candidates ICE).

### Opção 2 - Modo Manual (QR/Texto) - Sem qualquer servidor
Substitua a lógica de conexão por RTCPeerConnection puro + troca de offer/answer via QR ou copiar/colar texto.
- Um cria offer → mostra QR ou texto longo para o outro.
- Outro cola offer, gera answer → mostra de volta.
- Uma vez trocado, WebRTC conecta direto via IPs locais se no mesmo WiFi/hotspot.
- Para grupo pequeno: Topologia estrela (um "base" e outros conectam nele).

### Bluetooth
- Emparelhe o headset Bluetooth nas **configurações do celular** primeiro.
- No app, toque em **"Selecionar Microfone / Fone Bluetooth"**.
- Escolha o dispositivo com selo "BT". 
- O app roteará entrada (voz) e saída (áudio remoto) para ele.
- O link de comunicação continua sendo WebRTC sobre IP (WiFi preferred). Link de voz puro sobre BLE não é viável com latência/qualidade tática em PWA sem código nativo adicional.

O bug de "microfone desliga / áudio some temporariamente" foi corrigido com aquisição on-demand + liberação completa do hardware após cada PTT.

---

## Deploy em Produção (Servidor)

### Requisitos
- Servir via **HTTPS** (obrigatório para PWA + câmera + Service Worker)
- Recomendado: Cloudflare Pages, Vercel, Netlify ou Nginx

### Deploy Rápido (Recomendado)

**Opção 1 - Cloudflare Pages (Mais fácil)**

1. Faça upload da pasta `shin-kage-crypto` no GitHub
2. Conecte o repositório no Cloudflare Pages
3. Build command: (deixe vazio)
4. Output directory: `.`
5. Deploy

**Opção 2 - Nginx**

```nginx
server {
    listen 443 ssl http2;
    server_name radio.seudominio.com;

    root /var/www/shin-kage-crypto;
    index index.html;

    # Cache agressivo para assets
    location ~* \.(js|css|woff2|png|jpg|svg|ico)$ {
        expires 365d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Após o deploy

- Acesse via `https://seu-dominio.com`
- O app vai pedir para instalar como PWA
- Service Worker vai cachear os arquivos para uso offline

**Importante:** Nunca rode em `file://` em produção. Sempre use HTTPS.