# AJUSTES-ESPECIALISTAS

Projeto: **HyperDownload** (add-on Downloads, fork de gelenmedya/hyperdownload). Versão avaliada: 0.2.1.

## Diretriz de uso (Rede Especialistas)

- **Uso somente interno.** Este fork não é distribuído a terceiros.
- **Atualização automática desligada** (`auto_update = false`, `beta_updates = false`, `addons_auto_update = false`). Nenhuma atualização vem do upstream sem revisão nossa.
- **Nenhum add-on liga automaticamente.** Só os dois escolhidos (Downloads/HyperDownload e Terminal/inalterm) são instalados, e de forma manual.
- Sem helper de administrador e sem integrações de shell ligadas por padrão.
- Plano: corrigir os itens abaixo em paralelo ao uso interno e, depois de corrigidos e revisados, **passar a usar a nossa versão** (build próprio deste fork) no lugar do binário do upstream.
- Origem da análise: auditoria estática de segurança de 18/12/2026 (versão v1.3.0, commit e8df0b4). Nenhum achado Crítico ou Alto no código do aplicativo principal; os itens são de endurecimento.

## Ajustes necessários

| Id | Gravidade | Prio | O que ajustar | Onde (upstream) |
|----|-----------|------|---------------|-----------------|
| H1 | Médio | A | A extensão de navegador pede `<all_urls>`, `cookies`, `webRequest` e `nativeMessaging` e envia URL, referer e cookies do site ao programa local. Restringir as permissões a hosts necessários e enviar só os cookies do domínio do download. | `extension/manifest.json`, `extension/background.js` |
| H2 | Médio | A | Possível envio de cookies em redirecionamento para outro host (não confirmado; contradiria o PRIVACY.md do add-on). Descartar cookies ao mudar de host e cobrir com teste. | `hd-engine/src/net.rs:17,67-69` |
| H3 | Baixo | M | Abre porta por UPnP para BitTorrent. Deixar desligado por padrão ou opt-in. | `hd-torrent/src/engine.rs:294-297` |
| H4 | Baixo | M | Binários e CI sem assinatura e sem pin por SHA nas ações. Fixar as ações por SHA e assinar nossos builds. | `.github/workflows` |
| H5 | Info | B | Registro de mensagem nativa em HKCU (esperado); documentar a remoção. | instalação |

## Já verificado e sem problema

Servidor local só em 127.0.0.1, com token, bloqueio de Origin e proteção contra DNS rebinding. Sem telemetria, sem keylogger, sem captura de tela. Hash do zip publicado confere com o catálogo.
