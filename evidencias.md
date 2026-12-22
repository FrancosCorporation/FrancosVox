# Evidências | FrancosVox

Testes, medições, resultados e incidentes.

## Consolidado em 22/12/2026

Extraído dos documentos soltos do projeto; a origem está entre parênteses. Os originais estão em `.quarentena/2026-12-22/FrancosVox/` e no histórico do git. Datas e estados são os da época de cada documento.

- Nenhuma das fontes traz datas explícitas; as medições abaixo estão registradas sem data (PLANNING.md)
- GPU Vulkan confirmada no log: `AMD Radeon RX 6750 XT (RADV NAVI22)` — `use gpu = 1` (PLANNING.md)
- `voxtype setup check` → todos os checks passam (ydotool, wl-copy, modelo, grupos) (PLANNING.md)
- Socket de áudio `audio.sock` funciona: 703 frames/7s durante gravação (PLANNING.md)
- Fase 1: 6,5s de áudio transcritos em 0,67s na GPU (PLANNING.md)
- Fase 2: transcrição em tempo real (GPU) — 6,5s de áudio → ~0,7s (PLANNING.md)
- Modelo `large-v3` (3 GB) demora ~12 s para carregar; `large-v3-turbo` (1,6 GB, já baixado) carrega em ~1 s na GPU (PLANNING.md)
- Fase 2 concluída inclui fix do stall de colagem de ~50s: remoção do wtype + limpeza do clipboard (PLANNING.md)
- Testes Fase 2 aprovados: reiniciar sessão/daemon → atalho funciona sem comando manual; gravar → onda anima com a voz (speaker se move); transcrever → texto cai na caixa de diálogo focada, com stall do wtype eliminado (PLANNING.md)
- Incidente de colagem: com `wtype` instalado o texto só aparecia ~50s depois, estado preso em `transcribing`; após `sudo apt remove wtype` + `bash scripts/voxtype-start`, a colagem via ydotool leva ~1,5s — log mostra "Text pasted via clipboard + ctrl+v" logo após "Transcribed" (docs/TROUBLESHOOTING.md)
- Latência em CPU: 60–120 s com `large-v3-turbo` (docs/TROUBLESHOOTING.md)
- Erro registrado no log: `wtype failed: Compositor does not support the virtual keyboard protocol` (docs/TROUBLESHOOTING.md)
- Log esperado de GPU: `ggml_vulkan: Found 1 Vulkan devices:` / `ggml_vulkan: 0 = AMD Radeon RX 6750 XT (RADV NAVI22) (radv)` / `whisper_init_with_params_no_state: use gpu = 1` (docs/TROUBLESHOOTING.md)
- Verificação do socket do ydotool: `ls -la /run/user/$UID/.ydotool_socket` → `srw-rw-rw- 1 servidor servidor ... .ydotool_socket` (docs/SETUP.md)
- Erro de OSD documentado: `Failed to spawn voxtype-osd: No such file or directory` (docs/TROUBLESHOOTING.md)

## Revisão de 22/12/2026

- `whisper-http-server.js`: fala com aspas devolvia outra linha do registro no lugar do texto. Corrigido e provado antes e depois com a função isolada; o projeto não tem suíte de testes.
