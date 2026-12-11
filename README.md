# 🚗 Revisões do Carro

App web para controlar o plano de manutenção de um carro: quanto falta para cada troca, histórico de serviços e quanto já foi gasto. Feito para um **Hyundai i30 2.0 16V (2010/2011)**, mas os itens e intervalos são editáveis.

Roda 100% no navegador, num único arquivo HTML, sem backend e sem framework. Os dados ficam salvos no `localStorage`.

## Funcionalidades

- **Odômetro**: atualiza a quilometragem atual e mostra quando foi atualizada.
- **Plano de manutenção** com 16 itens (óleo, filtros, velas, correia dentada, fluidos, pastilhas, alinhamento, suspensão, bateria…), cada um com intervalo por **km e por tempo**.
- **Status automático** de cada item: 🔴 vencido · 🟡 perto (≥ 85%) · 🟢 em dia · ⚪ sem registro, com barra de desgaste.
- **Registro de serviços**: data, km, valor, oficina e observação.
- **Histórico** com total gasto e exclusão com confirmação.
- **Intervalos editáveis** para seguir o manual ou a oficina.
- **Backup/restauração** em JSON (copiar e colar).
- **Tema claro/escuro** automático.

## Como usar

Abra o `index.html` no navegador. Também dá pra publicar no GitHub Pages: *Settings → Pages → Deploy from branch → main*.

## Tecnologias

HTML5 · CSS3 (custom properties, grid) · JavaScript puro · localStorage

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
