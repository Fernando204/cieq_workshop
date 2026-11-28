# Workshop Mercado Equestre 2026 — landing page

Página de inscrição do workshop online do CIEQ. Mesmo padrão visual do Rally Equestre e do Portal CNA
(fontes Archivo e Overpass Mono, azul-marinho e verde CIEQ, assinatura ESALQ + CIEQ).

As inscrições são gravadas pelo **back-end do sistema CIEQ** (o mesmo da plataforma, pasta `sistema/backend`),
na coleção `workshop_registrations` do MongoDB. Depois de salvar, a pessoa é levada para o grupo oficial do WhatsApp do CIEQ.
O antigo back-end em PHP (pasta `api/`, com SQLite) foi removido.

## Antes de publicar

| Onde | Campo | O que colocar |
|---|---|---|
| `assets/js/config.js` | `API_URL` | Endereço público do back-end do CIEQ (ex.: `https://api.cieq.com.br`). Em testes: `http://localhost:8083` |
| `backend/.../application.properties` | `workshop.community-link` | Link de convite do grupo do WhatsApp (`https://chat.whatsapp.com/...`) ou do canal do Instagram (`https://ig.me/j/...`) |
| `assets/js/config.js` | `COMUNIDADE` | `"whatsapp"` ou `"instagram"`: troca os textos e o botão da página |
| `backend/.../config/CorsConfig.java` | origens permitidas | O endereço onde a página do workshop estiver publicada (já incluídos `https://cieq.com.br` e `https://www.cieq.com.br`) |
| `assets/js/config.js` | `DATA_TEXTO`, `HORARIO_TEXTO`, `INICIO_ISO` | Já preenchidos: 10/12/2026 (quinta), 20h de Brasília |

Enquanto data e horário estiverem vazios, a página mostra "A confirmar".
Enquanto o link da comunidade estiver vazio, a inscrição é salva e a pessoa vê "em breve você receberá o convite".

O link da comunidade fica só no servidor, de propósito: ninguém consegue pegá-lo no código da página sem se inscrever.

## Como publicar

A página é estática (HTML, CSS e JS): envie a pasta para qualquer hospedagem e aponte o domínio para o `index.html`.
Não precisa de PHP nem de banco no servidor da página.

## Endpoints usados (back-end CIEQ)

- `POST /workshop/registrations` — público. Recebe o formulário e devolve `{ ok, link }`.
  Erros de campo voltam com status 422 e `fields: { nome | email | telefone | consentimento: "mensagem" }`;
  excesso de envios do mesmo IP volta com 429 (limite em `workshop.max-per-hour`, padrão 20 por hora).
- `GET /workshop/registrations` — só para usuários logados com `role: "ADM"`. Para os demais: 403.

## Ver e exportar as inscrições

Abra `inscricoes.html` (ex.: `https://SEU-DOMINIO/inscricoes.html`) e entre com a **conta da Plataforma CIEQ**.
Só contas com papel **ADM** veem a lista; as outras recebem "Acesso restrito".
Lá você vê o total, as inscrições das últimas 24 h e as principais origens, busca por nome, e-mail, telefone ou rede social,
abre o WhatsApp da pessoa com um clique e baixa a lista em planilha (**CSV que abre direto no Excel**, com acentos corretos).

O login usa o cookie de sessão do back-end (o mesmo da plataforma). Se a página do workshop e a API estiverem em domínios
diferentes em produção, o cookie `AUTH_TOKEN` precisa ser `Secure` e `SameSite=None` para ser enviado.

O que é guardado: nome, e-mail, telefone/WhatsApp, rede social, data, origem da campanha (`utm_source`,
`utm_campaign` etc., se o link divulgado tiver esses parâmetros), IP e navegador (para barrar robôs).
Se a mesma pessoa se inscrever de novo com o mesmo e-mail, os dados são atualizados, sem duplicar.

Dica: divulgue links diferentes por canal para saber de onde vêm as inscrições, por exemplo
`?utm_source=instagram`, `?utm_source=whatsapp`, `?utm_source=email`.

## Prévia do link no WhatsApp

Quando o domínio estiver definido, troque em `index.html` a linha
`<meta property="og:image" content="assets/img/og-workshop.jpg">` pelo endereço completo,
por exemplo `https://workshop.cieq.com.br/assets/img/og-workshop.jpg`. Assim a imagem aparece ao colar o link.

## Outros ajustes

- `MOSTRAR_ESALQ: false` em `assets/js/config.js` oculta a marca ESALQ em toda a página (a logo usada é a oficial, do Manual de Identidade Visual da ESALQ).
- `MODO_PREVIA` deve ficar `false` no site publicado (true só serve para a prévia de demonstração).
- Fotos da equipe: `assets/img/equipe/` (720 × 900 px). A foto do Dr. Roberto foi recebida em 250 px
  e foi ampliada; se houver uma versão maior, basta substituir `roberto.webp` com o mesmo nome.
