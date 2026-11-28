# Painel SEMA/AC — Monitoramento de Metas (Plano Bienal 2025–2026)

## Continuidade entre contas e dispositivos (ler primeiro)

Este projeto é trabalhado com **duas contas do Claude** e em **quatro dispositivos** (Windows de casa, computador da
SEMA, Mac e iPhone/sessões na nuvem). Cada computador tem a **sua cópia**; o GitHub tem a oficial. A conversa não passa
de uma sessão para outra: o que vale é o que está no repositório.

**Regras de sincronização — o Claude segue sem o usuário precisar pedir:**
1. **Ao começar a sessão**: o aviso automático `.claude/hooks/sincronia.sh` diz se há novidades no GitHub ou trabalho
   local não enviado. Antes de qualquer outra tarefa: `git pull --rebase` (se houver alterações locais, `git stash` antes
   e `git stash pop` depois) e ler o `PROGRESSO.md`. Se houver commit ou alteração local sem enviar, contar ao usuário.
2. **Ao terminar cada tarefa**: lembrar o usuário de salvar e oferecer commit + push. Trabalho não enviado fica preso
   neste computador e os outros não o veem.
3. **Quando o usuário pedir "salva o progresso"** (ou avisar que os tokens estão acabando): atualizar o `PROGRESSO.md`
   (feito, pela metade, próximo passo, decisões, o que já foi aplicado no banco ou publicado), depois commit e push na `main`.
4. **Nunca encerrar uma sessão com trabalho sem push sem avisar o usuário.**

Regras e decisões permanentes vão para este `CLAUDE.md`. O `PROGRESSO.md` é o diário curto da passagem de bastão.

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
