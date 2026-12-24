# Plano | FrancosVox

**Regra de limpeza:** ao terminar cada tarefa, apague o que você criou para testar ou gerar (temporários, bancos e volumes de teste, contêineres, imagens, builds, capturas, logs) e confira que saiu; reutilize o mesmo banco de teste; nunca apague o que não criou, dados reais, saves, entregas ou o que outra sessão esteja usando.

Pendências, próximos passos e decisões em aberto.

## Consolidado em 22/12/2026

Extraído dos documentos soltos do projeto; a origem está entre parênteses. Os originais estão em `.quarentena/2026-12-22/FrancosVox/` e no histórico do git. Datas e estados são os da época de cada documento.

- Criar `~/.config/autostart/voxtype.desktop` → executa `voxtype-start` no login (correção de P1) — item ainda não marcado (PLANNING.md)
- `scripts/apply.sh`: instalar o autostart do daemon (e não só o do auto-update) — pendente (PLANNING.md)
- Verificar `config.toml` sem dados pessoais antes da publicação (repo público) — pendente (PLANNING.md)
- `git push` para `origin` (FrancosCorporation/voxtype-br) — pendente (PLANNING.md)
- Conferir o README renderizado no GitHub — pendente (PLANNING.md)
- Marcar release/tag se aplicável — pendente (PLANNING.md)
- Fase 3 (documentação e publicação) pendente; Fase 1 (diagnóstico) e Fase 2 (correções) concluídas (PLANNING.md)
- Checklist final de instalação todo sem marcar: `voxtype --version` → 0.7.1+; modelo `large-v3-turbo` em `~/.local/share/voxtype/models/`; `dotool_xkb_layout = "br"` no config; `ydotoold` rodando + socket acessível; atalho `Ctrl+Shift+Espaço` no GNOME; `sudo voxtype setup gpu --enable` ou `voxtype-start` → log mostra Vulkan device; `voxtype-osd` no `PATH` (docs/SETUP.md)
- Decidir valor de `pre_type_delay_ms`: `600` em PLANNING.md contra `450` em docs/SETUP.md e docs/TROUBLESHOOTING.md (PLANNING.md)
- Alinhar `driver_order`: `["dotool", "ydotool", "clipboard"]` em docs/SETUP.md contra `["ydotool", "clipboard"]` em docs/TROUBLESHOOTING.md (docs/SETUP.md)
- Alinhar posição do OSD: "parte inferior central da tela" (PLANNING.md, docs/SETUP.md) contra "no topo da tela" (docs/TROUBLESHOOTING.md) (docs/TROUBLESHOOTING.md)
- Resolver divergência sobre o autostart: PLANNING.md trata a instalação do autostart do daemon como pendente, mas docs/SETUP.md afirma que `scripts/apply.sh` já instala `voxtype.desktop` e `voxtype-update.desktop` (docs/SETUP.md)
- Esclarecer qual script é o entrypoint de login: `francosvox-start` (docs/TROUBLESHOOTING.md, seção 13) contra `scripts/voxtype-start` (docs/SETUP.md) (docs/TROUBLESHOOTING.md)
- Evitar duas formas simultâneas de subir o daemon (systemd e script): "prefira um só método de inicialização" (docs/TROUBLESHOOTING.md)
