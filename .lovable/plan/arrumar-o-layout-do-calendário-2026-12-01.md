# Arrumar o layout do calendário

## Problema
O calendário usa nomes de estilo de uma versão antiga do componente de calendário, mas o app tem a versão nova instalada. Por isso as setas ficam soltas à esquerda, os dias da semana ficam amontoados ("segterquaquisexsab") e o mês fica desalinhado.

## O que será feito
- Ajustar o componente de calendário compartilhado para os nomes de estilo da versão atual:
  - Mês e ano centralizados no topo, com as setas "<" e ">" nas laterais.
  - Dias da semana (dom, seg, ter...) alinhados em colunas sobre os números.
  - Dia selecionado em azul, dia de hoje destacado, dias de outros meses esmaecidos.
- Nada muda no funcionamento (seleção de data, formato DD/MM/YYYY, idioma português).

## Observação
Como o calendário é o mesmo em todo o app, a correção vale também para os outros campos de data, não só Contas a Pagar.

## Detalhes técnicos
- Arquivo: `src/components/ui/calendar.tsx` (react-day-picker v9).
- Trocar chaves v8 (`caption`, `nav_button_*`, `table`, `head_row`, `head_cell`, `row`, `cell`, `day_selected`, `day_today`, `day_outside`...) pelas v9 (`month_caption`, `button_previous/next`, `month_grid`, `weekdays`, `weekday`, `week`, `day`, `day_button`, `selected`, `today`, `outside`, `disabled`, `range_middle`, `hidden`), mantendo as mesmas classes visuais.
