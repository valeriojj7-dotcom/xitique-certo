# Xitique Certo MZ

App para organizar grupos de xitique: membros, ordem de recebimento, rondas,
contribuições pago/pendente/atrasado, lembretes e recibos no WhatsApp.
**Nunca guarda dinheiro** — contribuições vão directamente entre membros.

- Sem plano grátis. Plano único: 199 MT/mês por grupo; grupo bloqueado até pagamento aprovado.
- Pro: **199 MT/mês por grupo** (membros ilimitados), pago por M-Pesa para
  **844551612 — Valerio Joao Guilengue**; cliente cola a confirmação na app,
  pedido fica pendente e só é libertado após aprovação manual no WhatsApp
  (SQL de aprovação no fim de `supabase.sql`).

## Publicar (GitHub Pages + Supabase partilhado)
1. Executar `supabase.sql` no SQL Editor do projecto Supabase partilhado
   (`oztzipuidkwetrpswihq`). Idempotente; tabelas `xc_*` com RLS por dono.
2. Criar repo público `xitique-certo` e enviar: `index.html`,
   `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`,
   `xitique-certo.apk`. Activar Pages (main, raiz).
   URL prevista: https://valeriojj7-dotcom.github.io/xitique-certo/
3. Supabase Auth: adicionar esse URL aos Redirect URLs (login Google).
4. Testar: conta, grupo, membros, ronda, marcar pago, recibo/lembrete WhatsApp,
   limite 6 membros, pedido Pro pendente (sem aprovar).

## APK
Wrapper WebView (`mz.xitiquecerto.app`, Android 7+), botão “Instalar app”
descarrega `xitique-certo.apk`. Fonte em
`~/workspace/goals/xitique-certo-mz/hidden_files/android-app/` (`build.sh`,
toolchain em `~/.cache/cc-apk/toolchain`). Manter `debug.keystore` para
actualizações instalarem por cima. Login email/senha é o mais fiável no APK;
Google pode ser bloqueado em WebView. Precisa de internet.
