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
