# Romaneio Santa Branca: edição em massa e férias (18/12/2026)

## O que mudou

- Aba **Edição em massa** em `admin-tools/romaneio.html` (versão 2.20.0): suspender ou definir quantidade para vários clientes, por período e dias da semana.
- As edições ficam em `dados.rules.schedules` e são aplicadas sobre a base. Dias futuros não são gravados em `dados.days`, porque dia salvo conta no financeiro como entregue.

## Lançado no banco (mensagem do cliente)

| Período | Cliente | Edição |
|---|---|---|
| 21/12/2026 a 03/01/2027 | Secretaria da Educação, Garagem | Suspender |
| 21/12/2026 até novo aviso | Merenda Escolar | Suspender |
| 04/01/2027 até novo aviso | Garagem | 15 francês (base normal: 50) |

A Secretaria da Educação volta sozinha à base (20 de leite) em 04/01/2027.

## A confirmar

- A mensagem diz "Data: 04/01/27, entregar 15 unidades na Garagem". Foi lançado como 15 por dia **a partir** de 04/01; se for só naquele dia, pôr 04/01/2027 no campo "Até".
- A mensagem não cita as escolas. Elas foram zeradas à mão nos dias 15 a 18/12, mas a base continua com as quantidades normais a partir de 21/12.

## Teste

Cópia da página com banco falso no navegador: datas, dias salvos intactos, mescla com outra aba, alterar, remover e impressão.
