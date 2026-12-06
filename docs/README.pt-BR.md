# atieclxx-fix (guia rápido em português)

O `atieclxx.exe` (AMD External Events Utility), que vem com o driver AMD Radeon, tem um bug: a cada segundo ele copia o próprio arquivo (677 KB) para o disco do sistema, o que dá **40–55 GB por dia**, mesmo com o PC parado. Esta correção bloqueia só essa cópia. O serviço da AMD continua rodando, então FreeSync e atalhos continuam funcionando.

Explicação completa (em inglês): [README](../README.md)

## Ainda preciso disso?

Não, se o seu driver estiver atualizado: a AMD já corrigiu o bug em todas as placas afetadas. O **Adrenalin 26.11.1** (12 de novembro de 2026) corrigiu as RX 7000 e mais novas, o **26.11.2** (18 de novembro) as RX 5000 e RX 6000, e o **26.12.1** (dezembro) as Polaris e Vega.

| Sua placa | Driver com a correção da AMD |
|---|---|
| **RX 7000, RX 9000** | Adrenalin 26.11.1 ou mais novo |
| **RX 5000, RX 6000** | Adrenalin 26.11.2 ou mais novo (o 26.11.1 não corrigia) |
| **Série RX 400/500 (como a RX 580), Vega, Radeon VII** | Adrenalin 26.12.1, o driver separado para Polaris e Vega |

Se você aplicou esta correção, rode de novo depois de atualizar e aperte **F**: ela remove o bloqueio quando o driver novo não precisa mais dele. Se não puder atualizar o driver, esta correção continua funcionando (passos abaixo).

## Como usar

1. Baixe o **[atieclxx-fix.zip](https://github.com/candygoogy/atieclxx-fix/releases/latest/download/atieclxx-fix.zip)** e extraia (botão direito → **Extrair Tudo**). Rodar de dentro do zip não funciona.
2. Dê dois cliques em **`Fix-SSD-Writes.cmd`** e aceite o pedido de administrador.
3. Aperte **F**.

O script mede as gravações, aplica a correção e mede de novo, para você ver o número cair para zero. Se o seu PC não tiver o problema, ele não muda nada.

- **C**: só verifica, sem mudar nada. `AFFECTED` quer dizer afetado; `OK` quer dizer que está tudo certo.
- **U**: desfaz a correção.
- Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**. O Windows mostra isso para qualquer script baixado da internet. A correção inteira é um único arquivo PowerShell que dá para ler.
- Depois de atualizar o driver da AMD, rode de novo e aperte **F**.

Dúvidas ou resultados? Abra uma [issue](https://github.com/candygoogy/atieclxx-fix/issues) (pode ser em português) com a saída do **C**.
