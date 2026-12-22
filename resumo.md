# Resumo de intervenção — FrancosVox

**Data:** 30/11/2026  
**Escopo:** reinício e conferência da instância local do FrancosVox.

## O que foi feito

- Identificado o launcher oficial em `/home/servidor/.local/bin/francosvox-start` e usado para reiniciar o daemon de voz.
- A primeira chamada foi feita sem o ambiente gráfico e o OSD não conseguiu inicializar GTK. A segunda chamada foi repetida com `DISPLAY=:0`, `XAUTHORITY=/run/user/1000/.mutter-Xwaylandauth.UELBZ3`, `XDG_RUNTIME_DIR=/run/user/1000` e o bus D-Bus da sessão.
- O launcher iniciou `/usr/lib/voxtype/voxtype-vulkan daemon` (PID 4081126). O modelo `large-v3-turbo` carregou no backend Vulkan; o log confirmou “Model loaded, ready for voice input”.
- O log registrou transcrições concluídas de 14,8 s, 24,7 s e 2,3 s de áudio. `voxtype status` mostra `stopped`, que neste estado significa sem gravação ativa; o daemon segue executando.
- O OSD está em execução como processo filho `voxtype-osd` (PID observado 4081157), com o ambiente gráfico correto.
- A bandeja `francosvox-tray` não estava rodando. Ela foi iniciada manualmente com o ambiente da sessão; continua ativa como PID 4096439. O único aviso foi de API de ícone depreciada, sem falha de inicialização.
- O serviço `ydotoold` do sistema permaneceu ativo durante o reinício.

## Observações e limites

- Há dois daemons `ydotoold`: o serviço de sistema do FrancosVox (socket `/tmp/.ydotool_socket`) e o serviço de usuário do pacote (socket `/run/user/1000/.ydotool_socket`). O `/proc/bus/input/devices` mostra dois dispositivos virtuais com o nome `ydotoold virtual device`. Nenhum serviço foi alterado ou desativado; ainda não há prova de que essa duplicidade seja a causa do defeito relatado.
- O log do script de inserção registra `wl-copy` e o envio da combinação Ctrl+Shift+V. Isso confirma que o script tentou colar; não confirma que o aplicativo em foco recebeu o texto.
- O sintoma específico chamado de “bugado” não foi informado ainda. A gravação/transcrição, o daemon, o OSD e a bandeja estão ativos; a etapa de colagem em um aplicativo externo precisa ser confirmada se esse for o problema observado.

## Estado ao fechar esta nota

- Voxtype/Vulkan: ativo, modelo carregado, sem gravação em andamento.
- OSD: ativo.
- Bandeja: ativa após início manual.
- `ydotoold` sistema: ativo; serviço de usuário também permanece ativo.
- Nenhuma configuração persistente foi alterada nesta intervenção.

## Consolidado em 22/12/2026

Extraído dos documentos soltos do projeto; a origem está entre parênteses. Os originais estão em `.quarentena/2026-12-22/FrancosVox/` e no histórico do git. Datas e estados são os da época de cada documento.

- Objetivo: ditado por voz (voice-to-text) em Português do Brasil no Linux (GNOME Wayland), com transcrição em tempo real via GPU (Vulkan/Whisper), feedback visual com onda senoidal animada e inserção automática do texto na caixa de diálogo onde o cursor estava, acionado pelo atalho global `Ctrl+Shift+Espaço` (PLANNING.md)
- Stack instalada: Voxtype 0.7.1 em `/usr/bin/voxtype` (wrapper com suporte a `VOXTYPE_GPU=1`), binário GPU em `/usr/lib/voxtype/voxtype-vulkan`, GPU `AMD Radeon RX 6750 XT (RADV NAVI22)` (PLANNING.md)
- Fluxo: gravação → transcrição → colagem; OSD lê o estado (`idle`/`recording`/`transcribing`) via state file e o áudio via `audio.sock` (PLANNING.md)
- P1 — atalho morto após reboot: o daemon não tem autostart; só o auto-update sobe no login e `apply.sh` só reinicia o daemon quando há versão nova (PLANNING.md)
- P2 — sem onda senoidal: o `voxtype-osd` original era um ícone de bandeja (AppIndicator), não um overlay visível (PLANNING.md)
- P3 — inserção fora da caixa: qualquer janela que roube foco no meio do fluxo joga a colagem no lugar errado (PLANNING.md)
- P5 — `README.md` descrevia OSD "overlay no topo" mas o código era bandeja: documentação divergente da realidade (PLANNING.md)
- OSD (reescrito): overlay na tela com ícone de speaker/microfone + onda senoidal animada que cresce conforme o volume da voz; `recording` = vermelho, `transcribing` = azul pulsante, some em idle; ancorado na parte inferior central, pequeno, nunca cobre a caixa de diálogo (PLANNING.md)
- Regras anti-foco do OSD: `Gtk.WindowTypeHint.NOTIFICATION` + `set_accept_focus(False)` + `set_skip_taskbar_hint`; sem `present()`, apenas `show_all()` na posição definida; click-through via input shape vazia (PLANNING.md)
- `scripts/voxtype-toggle`: se o daemon não estiver rodando, avisar via notificação e iniciá-lo (auto-recuperação) em vez de falhar em silêncio; se o estado não existir, aguardar o daemon ficar `idle` antes de enviar `record start`; wrapper com debounce + trava durante a transcrição (PLANNING.md, docs/SETUP.md)
- Config `[whisper]`: `model = "large-v3-turbo"`, `language = "pt"`, `gpu_isolation = false` (sem recarregar o modelo a cada ditado) (docs/SETUP.md)
- Config `[output]`: `mode = "paste"` (Ctrl+V atômico, instantâneo e sem erro ABNT2), `paste_keys = "ctrl+v"`, `driver_order = ["dotool", "ydotool", "clipboard"]`, `pre_type_delay_ms = 450` (docs/SETUP.md)
- Regra permanente: remover o `wtype` (`sudo apt remove wtype`) — é incompatível com GNOME Wayland e travava a colagem por ~1 minuto (docs/SETUP.md)
- Motivo técnico: `wtype` usa o protocolo `zwp_virtual_keyboard_v1`, que o GNOME não implementa; o `ydotool` contorna usando `uinput` (nível de kernel) e funciona em qualquer compositor Wayland (docs/SETUP.md)
- `ydotoold` precisa de `/dev/uinput` → roda como root: `sudo nohup ydotoold -p /run/user/$UID/.ydotool_socket -o $UID:$UID -P 0666 > /tmp/ydotoold.log 2>&1 &` (docs/SETUP.md)
- Alternativa sem root (exige logout): `sudo usermod -aG input $USER` e reiniciar a sessão (docs/TROUBLESHOOTING.md)
- Instalação: `wget https://github.com/woheller69/voxtype/releases/latest/download/voxtype_amd64.deb` + `sudo dpkg -i voxtype_amd64.deb`; em erro de dependência `sudo apt-get install -f` (docs/SETUP.md)
- Dependências: `sudo apt install ydotool`; `sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-3.0 python3-cairo`; `sudo apt install wl-clipboard` (docs/SETUP.md)
- Modelo: `voxtype setup --download --model large-v3-turbo` grava em `~/.local/share/voxtype/models/ggml-large-v3-turbo.bin` (~1,6 GB); alternativa menor `voxtype setup --download --model small` (docs/SETUP.md)
- Configuração: `mkdir -p ~/.config/voxtype` e `cp config/config.toml ~/.config/voxtype/config.toml` (docs/SETUP.md)
- Regra GPU no `.deb`: `/usr/bin/voxtype` é symlink para binário em `/usr/lib/voxtype/` (avx2/avx512 = CPU, vulkan = GPU) e `VOXTYPE_GPU=1` não ativa GPU no `.deb` — só no wrapper do AppImage; usar `sudo voxtype setup gpu --enable` (uma única vez) ou `bash scripts/voxtype-start`, que executa `/usr/lib/voxtype/voxtype-vulkan` diretamente sem sudo (docs/SETUP.md)
- Reversão de GPU: `sudo voxtype setup gpu --disable` volta para CPU (docs/SETUP.md)
- OSD: `cp bin/voxtype-osd ~/.local/bin/` + `chmod +x ~/.local/bin/voxtype-osd`; o Voxtype detecta e inicia o OSD automaticamente se estiver no `PATH` (docs/SETUP.md)
- Atalho global sem logout: `bash scripts/setup-gnome-shortcut.sh` cria `Ctrl+Shift+Espaço → voxtype-toggle`; o hotkey embutido do voxtype requer o grupo `input` (evdev), que só ativa após logout (docs/SETUP.md)
- Fluxo de uso: clicar no campo → `Ctrl+Shift+Espaço` grava → falar → `Ctrl+Shift+Espaço` para, transcreve e cola no cursor; não clicar em outro lugar até o OSD azul sumir; se cair na janela errada, clicar na caixa certa e dar `Ctrl+V` (o texto continua no clipboard) (docs/SETUP.md)
- Regra de injeção: o voxtype injeta na janela focada no momento da injeção, não na que estava focada quando a gravação começou (docs/TROUBLESHOOTING.md)
- Diagnóstico de toggle morto: `voxtype record toggle` exige o daemon vivo (lê `voxtype.lock`); checar `voxtype status`, `ls -la /run/user/$UID/voxtype/voxtype.lock`, `tail -50 /tmp/voxtype.log`; estado travado em `transcribing` se reseta com `echo idle > /run/user/$UID/voxtype/state` + `bash scripts/voxtype-start` (docs/TROUBLESHOOTING.md)
- `francosvox-start` (usado no login e no reinício manual) verifica `~/.local/share/voxtype/models/ggml-large-v3-turbo.bin` antes de iniciar o daemon; se ausente ou vazio, baixa com `voxtype setup` e só continua quando o arquivo estiver disponível; avisa e aguarda até 20 min; logs em `/tmp/francosvox.log` e `/tmp/francosvox-model-download.log`; o download deve terminar com `Setup complete` e o daemon com `Model loaded, ready for voice input` (docs/TROUBLESHOOTING.md)
- Drivers Vulkan ausentes (`no GPU found`): `sudo apt install mesa-vulkan-drivers` (AMD/Intel) ou `sudo apt install nvidia-driver-545` (NVIDIA); conferir `ls -la /usr/lib/voxtype/` (docs/TROUBLESHOOTING.md)
- Comandos úteis: `voxtype config`, `voxtype status`, `voxtype setup check`, `voxtype record toggle`, `tail -f /tmp/voxtype.log`, `tail -f /tmp/ydotoold.log` (docs/TROUBLESHOOTING.md)
