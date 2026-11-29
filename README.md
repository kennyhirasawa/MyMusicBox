<div align="center">
  <img src="webroot/image.jpg" width="240" alt="MyMusicBox"/>

  # 🎵 MyMusicBox

  **Mantém a música a tocar. Mantém o FPS estável.**

  <sub>Módulo de otimização para jogos mobile · KernelSU (WebUI) · AxManager (plugin) · MediaTek</sub>

  ![version](https://img.shields.io/badge/version-3.0-white?style=flat-square)
  ![root](https://img.shields.io/badge/root-opcional-black?style=flat-square)
  ![platform](https://img.shields.io/badge/Android-MediaTek-black?style=flat-square)
</div>

---

## ✦ Sobre

**MyMusicBox** é um fork redesenhado do **[CMD-Tweaks](https://t.me/HoyoSlave)**, criado por **@HoyoSlave**.

Na lore da Puppet (FNAF), a música da caixa precisa continuar a tocar, senão ela sai. Aqui a ideia é a mesma:
a "música" é o seu orçamento de performance (margem térmica, bateria e clocks sustentados), e o objetivo é
**nunca deixar o aparelho fazer throttle e derrubar o FPS**.

Funciona com **root** (KernelSU, com WebUI completa) e **sem root** (AxManager, só os ajustes de sistema disponíveis).

## 🎛️ Conceito

| Elemento | O que faz |
|---|---|
| **Music Box** | Medidor de "corda" em tempo real: com folga térmica, sobe os boosts; quando desenrola, alivia antes do throttle do sistema. |
| **Gift Box** | Modo fechado: idle/balanceado, o mínimo ativo. |
| **Marionette** | Modo extremo, com aviso de calor e consumo. |
| **Strings** | Cada subsistema é um "fio". CPU, GPU e DRAM têm tensão 1 a 3 e reagem à corda; I/O, Rede e Touch são liga/desliga. Fios sem acesso (sem root) aparecem cortados. |
| **Prize Corner** *(roadmap)* | Perfis por jogo (Genshin Impact, Wuthering Waves, Zenless Zone Zero…). |
| **Give Gifts / Give Life** | Limpeza pré-jogo e boost de um toque durante a partida. |
| **Relatório 6 AM** | Resumo no fim da sessão: temperatura média, tempo de corda enrolada e consumo. |

> **Status (v3.0):** o motor Music Box, os Strings, o detector de capacidades, Give Life / Give Gifts e o relatório 6 AM
> já estão implementados. O Prize Corner (perfis por jogo) está no roadmap.

## ✅ O que já existe

**Touch & Sistema** *(sem root)*: Touch Boost, animações 0.5x, phantom killer off, trava 90 Hz, Game Mode API.

**MediaTek** *(root)*: I/O, VM (swappiness/dirty), GPU Boost (GED), CPU Boost (power mode + schedutil),
DRAM/DVFSRC, EAS off, rede de baixa latência (BBR se existir), kernel log silencioso.

**Resolução do jogo** *(experimental)*: `wm size`/`wm density` reduzidos só enquanto o jogo está aberto.

**Escanear MediaTek / Ver log**: mostra quais nós o seu kernel tem e o que foi aplicado.

Cada recurso é desfeito ao desligar e ao remover o módulo.
Os ajustes de kernel só rodam com root e só tocam nos nós que existirem no aparelho.

## 🧠 Como o motor funciona

Ao abrir um jogo da lista, o `loop.sh` inicia o `other/musicbox.sh`. A cada 3 segundos ele lê a temperatura (zonas térmicas
ou, sem acesso, a bateria) e calcula a **corda** de 0 a 100 em relação à temperatura-limite (padrão 46 °C):

- **Corda cheia** (≥ 60): sobe os fios (piso de clock da CPU, boost da GPU, DRAM se ligada).
- **Música estável**: mantém um piso leve.
- **Aliviando** (≤ 20): reduz o teto de clock a 85% antes do throttle do sistema, para evitar quedas bruscas de FPS.

Tudo o que o motor altera é guardado e **restaurado** ao fechar o jogo, ao trocar de modo e ao desinstalar.
O relatório "6 AM" é gravado no fim de cada sessão de 30 s ou mais.

## 🗺️ Roadmap

- [x] Motor adaptivo Music Box (corda térmica em tempo real)
- [x] Detecção de capacidades (`caps.sh`) e UI com Strings cortados/ativos
- [x] Relatório de sessão "6 AM"
- [ ] Prize Corner: perfis automáticos por jogo
- [ ] WebUI lendo tudo de `state.json` (hoje só a aba Music Box)
- [ ] Ajustes agressivos (limpeza de dados de apps de sistema) como **opt-in**

## 📲 Instalação

**KernelSU:** Módulos → Instalar a partir do armazenamento → selecione o `.zip` → reinicie.
**AxManager:** Plugins → Instalar → selecione o `.zip` (apenas ajustes sem root).

Configuração: `/storage/emulated/0/Android/media/.sosp/settings.ini`

## ⚠️ Aviso

DRAM/DVFSRC, CPU Boost e o perfil `extreme` aumentam **temperatura e consumo**.
Use por sua conta e risco. Testado no **Galaxy A17 4G (Helio G99)**; outros aparelhos podem se comportar diferente.

## 🙏 Créditos

Este projeto **só existe graças ao [@HoyoSlave](https://t.me/HoyoSlave)**, criador do **CMD-Tweaks**.
A ideia original, a estrutura e a base de código (perfis de performance, loop de modo jogo/diário, profiler,
gerenciamento térmico e a WebUI) são dele. Este fork adiciona o redesign, extras de touch e MediaTek e o conceito Music Box.

- 📢 Telegram do autor: https://t.me/HoyoSlave
- 💬 Grupo do projeto original: https://t.me/S_O_S_P
- 🌐 Site: https://hoyoslave.github.io
- 🔗 Repositório original do CMD-Tweaks: https://github.com/HoyoSlave/CMD-Tweaks
- Também há crédito a [@Rem01Gaming](https://t.me/Rem01Gaming) no `profiler.sh`, mantido no arquivo original.

Fork e ajustes: **@marklilly**
