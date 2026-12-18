# Plugin AlterVision para Claude

Conecta o Claude ao MCP da AlterVision (`https://api.painelalter.com/mcp`) e adiciona quatro skills:

| Skill | O que faz |
| --- | --- |
| `escala-do-time` | Escala de vendedores a partir do fluxo por hora e dia da semana e do tempo de atendimento |
| `relatorio-pdf` | Relatório PDF A4 na identidade visual AlterVision (layout em `references/layout-pdf.md`) |
| `plano-de-acao-meta` | Quanto falta para a meta, de onde pode vir e o que fazer, com o valor de cada ação |
| `conectividade-uptime` | Uptime das câmeras por loja e dia, horas sem dado e parcela do fluxo estimada |

## Quem é contado e como é avisado

- **Clientes da loja:** as câmeras AlterVision contam visitantes sem captar dado biométrico. O MCP
  entrega a contagem agregada de fluxo por loja e hora. Cada loja cliente é responsável por avisar
  os seus clientes de que há câmeras.
- **Vendedores:** o MCP traz o número e a duração dos atendimentos de cada vendedor
  (`get_metrics_from_sellers`). Os vendedores são usuários ativos da plataforma e aceitam os termos
  de uso, que preveem essa medição. As skills usam esses números só somados para a equipe; a
  `escala-do-time` usa os nomes para montar a escala.
- **Descrições dos vendedores (AlterVez):** nas lojas com AlterVez, o vendedor grava um áudio
  descrevendo o atendimento, e o MCP traz a transcrição desse áudio
  (`search_non_conversion_transcriptions`). A conversa com o cliente não é gravada. A
  `plano-de-acao-meta` lê essas descrições para achar o que o cliente pediu e a loja não tinha.

A identidade visual está em `skills/relatorio-pdf/references/identidade-visual.md`. O plugin não traz
o arquivo do logo: o `relatorio-pdf` baixa o PNG de <https://alter-visualid.s3.us-east-1.amazonaws.com/alter_logo_branco.png>.

## Instalar no Claude Code

```bash
claude plugin marketplace add altervision-ltda/alterdash-plugin
claude plugin install altervision@alterdash
```

Na primeira chamada de ferramenta, o Claude abre o login OAuth do painel (`/mcp/oauth/authorize`).

O `relatorio-pdf` precisa de Python 3 com `reportlab` (`pip install reportlab`).
