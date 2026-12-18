# Agendamento — Nicoly Machry

Sistema de agendamento da **Nicoly Machry** — *Transformando unhas em arte!*
Site da cliente + área privada (dashboard) dela, em vermelho bordô, creme e
dourado. Back-end serverless na Vercel, com bloqueio de horário no servidor
(duas clientes não pegam o mesmo horário).

> Estado: **cópia local, ainda não publicada.** Falta a logomarca definitiva
> e a publicação nas contas dela (ver "Para publicar" no fim).

## O que tem

**Site da cliente (`/`)**

- Procedimentos com preço (editáveis no dashboard), calendário do mês,
  horários livres de verdade (servidor), dados obrigatórios (nome completo,
  WhatsApp e data de nascimento) e autorização LGPD.
- Pagamento: Pix sinal de 50%, Pix integral com 5% de desconto, cartão de
  crédito (com InfinitePay configurada) ou pagar no dia. Modo festivo
  (alta demanda) tira o "pagar no dia".
- Cupom de desconto opcional (todos os procedimentos, um só, ou % por
  procedimento). Com cupom, o valor com cupom é o final — os 5% do Pix não
  somam. Sem cupom, os 5% do Pix integral continuam.
- Pix dentro do site via Mercado Pago (QR Code + copia e cola + timer +
  confirmação automática) e cartão via InfinitePay, quando ela cadastrar as
  chaves dela no dashboard. Sem cadastro, cai para chave Pix + comprovante
  no WhatsApp.
- Progresso do agendamento salvo no aparelho, lembrete `.ics` (1 dia e 3h
  antes), confirmação automática no próprio site.
- **Sem pacotes mensais** — nem no site, nem no dashboard, nem na API.

**Área da Nicoly (`/admin`, só com a senha dela)**

- Dashboard (clientes, agendamentos e faturamento de hoje/mês, gráfico de
  6 meses, agenda de hoje), Agenda (calendário do mês), Agendamentos (lista,
  agendamento manual, trocar dia/hora, cancelar/apagar, marcar pago),
  Dias e horários (semana normal + dia específico com horário especial ou
  fechado), Dias bloqueados, Clientes (aniversários, manutenção em atraso,
  fidelidade: a cada 8 manutenções, 1 grátis), Relatório, Finanças
  (despesas registradas; o sistema calcula o líquido), Estoque,
  Procedimentos (adicionar/editar/desativar, marcar manutenção, foto do
  trabalho dela), Cupons e Configurações.
- Configurações editáveis por ela: data de início, WhatsApp, **endereço**
  (começa "Endereço a confirmar"), chave Pix, % do tempo, calendário Google,
  modo festivo, Mercado Pago (Pix no site), InfinitePay (cartão) e
  notificações push no celular.
- Menu hambúrguer com todas as abas; sair exige a senha de novo.

## Valores e horários iniciais (ela edita tudo no dashboard)

Procedimentos: Alongamento molde F1 natural R$ 145, decoração simples
R$ 160, nail art/3D R$ 190 · Blindagem natural R$ 125, com esmaltação
simples R$ 130, nail art/3D R$ 150 · Esmaltação em gel R$ 75, nail art/3D
R$ 120 · Manicure tradicional R$ 40 · Pedicure tradicional R$ 40 ·
Pedicure em gel R$ 80 · Remoção da esmaltação em gel R$ 50 · Remoção de
alongamento R$ 70 · Manutenção natural R$ 110, decoração simples R$ 125,
nail art/3D R$ 150 (manutenções são valores iniciais para ela ajustar).

Horários iniciais: seg a sex 18:30 e 20:00; sábado 14:00, 16:00, 18:00 e
20:00; domingo fechado. WhatsApp: (65) 99698-4194. Endereço: a confirmar
(ela preenche em Configurações). Cada atendimento dura de 1h30 a 2h.

## Estrutura

```
api/_lib.js                 biblioteca compartilhada (config, cupons, pagamentos…)
api/public.js               API da página da cliente
api/admin.js                API privada (exige sessão)
api/push.js                 notificações push
api/infinitepay-webhook.js  confirmação de pagamento InfinitePay
api/mercadopago-webhook.js  confirmação de Pix Mercado Pago
public/index.html           site da cliente
public/client.js
public/admin.html           área da Nicoly
public/admin.js
public/style.css            bordô, creme e dourado
public/logo.png             logomarca provisória em texto (substituir)
public/manifest*.json       app instalável (cliente e área dela)
public/sw.js                service worker + push
test/smoke.js               testes locais (banco em memória e pagamentos simulados)
```

Banco: **Neon Postgres próprio da Nicoly** — banco gratuito
`agendamento-nicoly-machry-db`, criado só para este site e conectado pela
variável `DATABASE_URL` na Vercel (não é compartilhado com nenhum outro
site; as chaves são simples, sem prefixo). Agendamentos, clientes,
configurações, cupons, despesas e estoque vivem numa tabela `kv_store`
criada automaticamente na primeira chamada; o bloqueio de horário
(SET NX) e o contador de usos do cupom (INCR) são atômicos no banco.
Fotos dos procedimentos: Vercel Blob. Google Agenda e push são
opcionais (sem credencial, a reserva continua válida).

Segredos nunca ficam no código: senha da admin (hash no banco dela, criada no
primeiro acesso — ou variável `ADMIN_PASSWORD`), chave Pix, InfiniteTag +
chave de API e access token do Mercado Pago são cadastrados por ela no
dashboard e ficam só no servidor. Ver `.env.example`.

## Rodar local / testar

```bash
node test/smoke.js          # testes sem rede (banco em memória, pagamentos simulados)
npx serve public            # só o visual (a API precisa da Vercel/Neon)
# ou, com a CLI da Vercel e o DATABASE_URL de desenvolvimento:
vercel dev
```

## Para publicar (contas dela)

1. **Logomarca definitiva**: substituir `public/logo.png` (e, se quiser, os
   ícones em `public/icons/`) e trocar o bloco de texto do topo em
   `public/index.html`/`public/admin.html` pela imagem.
2. **GitHub dela**: criar o repositório e subir esta pasta.
3. **Vercel**: importar o repositório; criar/conectar o banco **Neon
   Postgres gratuito `agendamento-nicoly-machry-db`** (Storage → Neon;
   a variável `DATABASE_URL` entra sozinha no projeto). É o banco
   próprio dela, sem cartão e sem compartilhar com outro site.
   Criar/conectar um **Blob** para as fotos.
4. **Senha da área dela**: ela cria no primeiro acesso em `/admin`
   (ou definir `ADMIN_PASSWORD` nas variáveis de ambiente).
5. **Endereço e horários**: ela confirma em Configurações e em
   "Dias e horários".
6. **Pagamentos (opcional)**: chave Pix em Configurações; para Pix com QR
   Code no site, aplicação + access token do Mercado Pago dela; para
   cartão, InfiniteTag + chave de API da InfinitePay dela. Testar com um
   valor baixo antes de divulgar.
7. **Google Agenda (opcional)**: conta de serviço + compartilhar a agenda
   dela; variáveis `GOOGLE_SERVICE_ACCOUNT_JSON` e `CALENDAR_ID`.
8. **Notificações (opcional)**: chaves VAPID nas variáveis de ambiente
   (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`).
