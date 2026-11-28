# Painel SEMA/AC — Monitoramento de Metas (Plano Bienal 2025–2026)

## Continuidade entre contas e dispositivos (ler primeiro)

Este projeto é trabalhado com **duas contas do Claude** e em **três dispositivos** (Windows, Mac e
iPhone/sessões na nuvem). A conversa não passa de uma sessão para outra: o que vale é o que está no repositório.

- **Ao começar**: `git pull` e ler o `PROGRESSO.md` (estado atual e próximo passo).
- **Ao parar**, ou quando o usuário pedir "salva o progresso": atualizar o `PROGRESSO.md` (o que foi feito,
  o que ficou pela metade, próximo passo, decisões tomadas), depois commit e push na `main`.
- Regras e decisões permanentes vão para este `CLAUDE.md`. O `PROGRESSO.md` é o diário curto da passagem de bastão.

---

## O que é

Painel de monitoramento das metas da SEMA/AC (Plano Bienal 2025–2026): desempenho por eixo, metas e atividades,
execução financeira, PPA, score de qualidade e geração de relatórios para impressão.

## Estrutura

- **Arquivo único**: `index.html` (~3 MB) com HTML, CSS e JavaScript juntos. Não há build nem dependências locais.
- **Dados**: planilhas Google publicadas (`docs.google.com/spreadsheets/d/e/...`), lidas por `fetch` com proxies CORS
  de reserva (corsproxy.io, allorigins, codetabs).
- **Gráficos**: Chart.js 4.4.1 via cdnjs.
- **Relatórios**: janelas HTML geradas pelo próprio JS (por eixo, PPA, modificações, score de qualidade).
- Usa `localStorage` para preferências/estado local.

## Como rodar

Abrir o `index.html` no navegador (ou servir a pasta com qualquer servidor estático).

## Cuidados

- O arquivo é grande: edite trechos específicos (buscar pela função/seção), nunca reescreva o arquivo inteiro.
- O histórico antigo foi feito por upload no site do GitHub ("Add files via upload"); daqui em diante, commit e push pelo git.
