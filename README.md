# Sistema de Pedidos - Canal de Releases

Repositorio publico dedicado a distribuicao de versoes (`.exe`) e atualizacoes automaticas do **Sistema de Pedidos**, aplicacao desktop Windows em uso real.

O codigo-fonte principal permanece em repositorio privado por conter regras especificas da operacao.

## Como funciona a distribuicao

- Ao iniciar (e periodicamente em segundo plano), o aplicativo instalado consulta a release mais recente publicada neste repositorio via API do GitHub.
- Quando ha uma versao nova disponivel, o modulo de atualizacao baixa o executavel, valida o pacote e aplica a troca de forma automatica.
- O controle de versao minima obrigatoria, telemetria de instalacoes e backup comprimido na nuvem opera em um painel administrativo rodando em Cloudflare Workers (D1 + KV).

## Arquitetura da aplicacao principal

- **Desktop:** Python, CustomTkinter e SQLite (compilado com PyInstaller).
- **Financeiro:** conta consolidada por cliente com rateio de pagamentos parciais em centavos em transacao atomica.
- **Modo tablet offline-first:** sincronizacao versionada com tablet Android/Windows e acesso remoto automatico via tunel.
- **Licitacoes publicas:** consulta combinada ao PNCP, Compras RS e portal municipal com cache local separado e controle de rate limit.
