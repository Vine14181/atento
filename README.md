# Atento

Copiloto de IA para TDAH. É um PWA que alivia a memória de trabalho e ajuda a sair da paralisia causada pela sobrecarga de tarefas.

O app está no ar em <https://atento-tan.vercel.app>.

> **Aviso de licença**: Projeto pessoal publicado para avaliação/portfólio. Não licenciado para uso, cópia ou redistribuição. Todos os direitos reservados.

## Funcionalidades

- **Brain Dump com IA.** Você despeja o que está na cabeça, por texto ou voz, e a IA separa as tarefas (com micropassos, duração e prioridade), as notas e os alarmes.
- **Descomplicador.** Divide qualquer tarefa em 3 a 5 micropassos bem simples.
- **Disjuntor.** Modo de emergência que esconde tudo e mostra uma tarefa só.
- **Modo secretário.** Cada compromisso gera um alarme de preparação.
- **Hábitos.** Sequências (streaks) e contadores diários, sincronizados na nuvem.
- **Diário e conquistas.** Progresso do dia, consistência semanal e gamificação.

## Stack

- React 19 + Vite (PWA)
- Firebase Auth (Google) + Firestore
- Google Gemini via funções serverless da Vercel (chaves só no servidor; o ditado por voz também é transcrito pelo Gemini)
- Framer Motion, Lucide, canvas-confetti

## Rodando localmente

```bash
npm install
cp .env.example .env   # preencha com as suas chaves
npm run dev
```

O app exige um projeto Firebase próprio (Auth Google + Firestore) e uma chave do Gemini. Sem as chaves no `.env`, a IA não funciona.

## Deploy (Vercel)

Build, funções e rotas estão configurados em `vercel.json`. As funções ficam em `api/` (`ai`, `me` e `transcribe`). Variáveis de ambiente no painel da Vercel:

| Variável | Para que serve |
|---|---|
| `GEMINI_API_KEY` | motor de IA padrão (funções `ai` e `transcribe`) |
| `ANTHROPIC_API_KEY` | opcional, motor VIP (Claude) |
| `FIREBASE_WEB_API_KEY` | verificação do token de login no servidor |
| `VIP_EMAILS` | opcional, e-mails do motor VIP, separados por vírgula |
| `VITE_*` | as mesmas variáveis do `.env.example`, para o build do front |

Regras de segurança do Firestore em `firestore.rules` (dados isolados por usuário).
