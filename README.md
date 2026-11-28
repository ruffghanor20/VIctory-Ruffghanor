# VIctory: Ruffghanor Edition 🚀

[![Platform](https://img.shields.io/badge/Platform-Windows%20DirectX%2012-blue?style=for-the-badge)](https://github.com/ruffghanor20/VIctory-Ruffghanor)
[![License](https://img.shields.io/badge/License-GPL--3.0-green?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Compatibility-95%25%20High%20Performance-purple?style=for-the-badge)](https://github.com/ruffghanor20/VIctory-Ruffghanor)

**VIctory: Ruffghanor Edition** é a camada de compatibilidade definitiva para executar **Grand Theft Auto VI** (build v1.0.2.1 do Xbox Scarlett) no Windows x64.

Esta edição unifica e aprimora os maiores avanços técnicos desenvolvidos pelos principais forks da comunidade em um único motor universal de alto desempenho.

---

## 🌟 O que a Versão Ruffghanor Traz de Inovador?

```
                     ┌──────────────────────────────────────────────┐
                     │         VICTORY: RUFFGHANOR EDITION          │
                     │          (Compatibilidade Universal)         │
                     └──────────────────────┬───────────────────────┘
                                            │
     ┌──────────────────┬───────────────────┼───────────────────┬──────────────────┐
     ▼                  ▼                   ▼                   ▼                  ▼
[ Tommy & Ruffghanor ] [ Tapin Low-VRAM ]   [ trustno1-coder ]  [ DexNom FSR 3 ]   [ XCL Core ]
• Constant Buffers     • 8GB VRAM Stream    • Pipelines Ada     • FrameGen FSR 3   • Emulação CPU
• Escudo RAM (No OOM)  • ReBAR Buffers      • Max Throughput    • Upscaling        • Intel & AMD
```

### 1. Escudo Ativo de Memória RAM (Eliminação do Crash 0x8007000E)
- Monitoramento contínuo em tempo real do limite de commit do Windows e RAM física (`ram_sample` / `RamBand`).
- Descarte acelerado de texturas de host (de 10 minutos para **1.5s**) sempre que a memória do sistema entrar em estado de atenção.
- Teto fixo e seguro para janelas soltas de streaming (`VICTORY_WINDOW_BUDGET_MB=256`), liberando mais de 3.3 GB de RAM retida.
- Rotina de descarte de emergência (`emergency_trim`) antes de qualquer recusa de alocação no Direct3D 12.

### 2. Estabilidade de Texturas em Placas de 8 GB VRAM (Port Tapin)
- Tratamento de pressão de vídeo (`VICTORY_TEXTURE_PRESSURE_SKIP=2`), evitando que placas com 8 GB VRAM apresentem texturas cinzas, pretas ou roxas no mundo aberto.
- Suporte a buffers ReBAR (`VICTORY_WC_BAR=1`) mapeados diretamente para a memória da GPU.
- Cache inteligente de static-samplers (`VICTORY_LIBRARY_SAMPLER_ORDER=1`) preservando ~1.200 pipelines em biblioteca.

### 3. Leitura Direta de Constant Buffers & Desbloqueio de CPU (Port Tommy / Belobug)
- Tradução imediata de descritores e buffers constantes (`port_cbv`, `port_descriptors`), reduzindo o tempo de CPU por frame de ~40ms para ~16ms.
- Balanceamento de carga multi-thread com trabalhadores dedicados (`VICTORY_THIN_THREADS=6`, `VICTORY_LAND_THREADS=4`).

### 4. Compatibilidade Ampla de Processadores (Port XCL)
- Tradução e emulação das instruções exclusivas do processador do console (`clzero`, `monitorx`, `mwaitx`, `rdpru`), garantindo que tanto quem usa AMD Ryzen quanto quem usa Intel Core jogue sem falhas de instrução.

### 5. Controles Nativos e Teclado/Mouse
- Mapeamento nativo de Teclado e Mouse no estilo clássico do GTA V (`VICTORY_KBM_GTA=1`), sem necessidade de emuladores de controle externos.

---

## ⚡ Como Executar

### Pré-requisitos
- Windows 10/11 x64
- Placa de Vídeo com suporte a DirectX 12 (NVIDIA GeForce RTX / GTX ou AMD Radeon RX)
- Cópia legalmente obtida do executável do jogo (`game_scarlett_master.exe`)

### Execução Recomendada (via Script Otimizado)
Crie ou execute o arquivo `JOGAR_GTA_VI.bat` na pasta raiz do seu jogo:

```bat
@echo off
title GTA VI - VIctory (Ruffghanor Edition)
cd /d "%~dp0"
set VICTORY_PORT_CONSTANTS=1
set VICTORY_PORT_DESCRIPTORS=1
set VICTORY_PORT_CBV=1
set VICTORY_PORT_GUARD=1
set VICTORY_PORT_JOURNAL=1
set VICTORY_PRELUDE_POOL=1
set VICTORY_SPARE_MB=128
set VICTORY_WINDOW_KB=512
set VICTORY_WINDOW_TAILS=1
set VICTORY_WINDOW_BUDGET_MB=256
set VICTORY_TEXTURE_SWEEP=whole
set VICTORY_TEXTURE_PRESSURE_SKIP=2
set VICTORY_WC_BAR=1
set VICTORY_THIN=1
set VICTORY_THIN_THREADS=6
set VICTORY_LAND_THREADS=4
set VICTORY_UNDER_THREADS=4
set VICTORY_AMBIENT=0.8
set VICTORY_KBM_GTA=1
set VICTORY_FRAME_INTERVAL_MS=16.667
set VICTORY_OUTPUT=1920x1080
.\victory.exe play .\game_scarlett_master.exe --preload
pause
```

---

## 🛠️ Compilação a partir do Código-Fonte

Requisitos:
- Rust 1.88+ (Edition 2024)
- Windows SDK com Visual C++ Build Tools

```powershell
# Compilar versão otimizada release
cargo build --release -p victory
```

O binário final será gerado em `target/release/victory.exe`.

---

## 📜 Créditos e Licença

Distribuído sob a licença **GPL-3.0-or-later**.
Agradecimentos e créditos à comunidade de desenvolvedores do VIctory e XCL:
- Marvisak (VIctory base)
- crbns (VIctory-Tapin)
- DesignWithTommy & Belobug (VIctory-Belobug-AMD)
- trustno1-coder & Kemerd (VIctory-NVIDIA)
- DexNom (VIctory FSR)
- Equipe xcl-dev (XCL)
- Ismael Reichert (Ruffghanor) — Unificação, otimizações universais de memória e instalador.
