# Sistema de Pedidos - Canal de Releases

Repositório público dedicado à distribuição de versões (\.exe\) e atualizações automáticas do **Sistema de Pedidos**, aplicação desktop Windows em uso real.

O código-fonte principal permanece em repositório privado por conter regras específicas da operação.

## Como funciona a distribuição

- Ao iniciar (e periodicamente em segundo plano), o aplicativo instalado consulta a release mais recente publicada neste repositório via API do GitHub.
- Quando há uma versão nova disponível, o módulo de atualização baixa o executável, valida o pacote e aplica a troca de forma automática.
- O controle de versão mínima obrigatória, telemetria de instalações e backup comprimido na nuvem opera em um painel administrativo rodando em Cloudflare Workers (D1 + KV).

## Arquitetura da aplicação principal

- **Desktop:** Python, CustomTkinter e SQLite (compilado com PyInstaller).
- **Financeiro:** conta consolidada por cliente com rateio de pagamentos parciais em centavos em transação atômica.
- **Modo tablet offline-first:** sincronização versionada com tablet Android/Windows e acesso remoto automático via túnel.
- **Licitações públicas:** consulta combinada ao PNCP, Compras RS e portal municipal com cache local separado e controle de rate limit.
