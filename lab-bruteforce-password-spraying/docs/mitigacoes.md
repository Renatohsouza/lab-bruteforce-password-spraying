# Mitigações e detecção

| Risco observado | Controle preventivo | Sinal para monitoramento |
|---|---|---|
| Senhas fracas/reutilizadas | política de senha e MFA | autenticações anômalas |
| Tentativas repetidas | rate limiting e atraso progressivo | falhas em sequência |
| Password spraying | detecção por origem e janela temporal | falhas distribuídas entre contas |
| SMB exposto | firewall, segmentação e desativação do desnecessário | conexões SMB fora do padrão |
| Formulário vulnerável | controles no servidor, CSRF e sessão segura | picos de POST e falhas de login |

Evite depender exclusivamente de bloqueio por conta: um atacante pode provocar bloqueios deliberados e causar indisponibilidade. Combine limitação, análise comportamental, MFA e alertas.
