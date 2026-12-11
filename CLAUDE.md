# Mascarenhas Suplementos — contexto do projeto

> Arquivo de memória do projeto. Numa conversa nova com o Claude, envie este arquivo
> (ou conecte o repositório) e diga: **"Leia o CLAUDE.md e continue de onde paramos."**
> Atualize a seção "Histórico" ao fim de cada sessão.
> Última atualização: **11/12/2026**.

## Sobre o Rafael (dono) — ler primeiro

Entrevista feita em 11/12/2026.

- **Nome:** Rafael. Trabalha **sozinho**, sem sócio nem funcionários.
- **Negócio principal hoje: Farol Digital**, uma empresa de **criação de sites**. Ele faz os sites **com o Claude**.
- **Mascarenhas Suplementos está PARADA** no momento (loja 100% virtual). Só mexer nela se ele pedir.
- **Foco atual:** ajudar **somente no Farol Digital**. O projeto deve crescer até virar a principal fonte de renda.

### Farol Digital

- **Preço:** **R$ 299,90** pela criação do site + **R$ 50,00/mês** de manutenção.
- **Clientes:** nenhum fechado ainda (dez/2026).
- **Meta:** **fechar o 1º cliente no mês.**
- **Nichos:** ainda procurando. Quer testar vários nichos com potencial para vender sites.
- **Marca:** já tem logo (está no perfil do WhatsApp). Sem nome registrado e sem Instagram. Usa o
  **WhatsApp pessoal** para o Farol.
- Portfólio: não informado (perguntar se já tem sites prontos para mostrar).

### Como trabalhar com o Rafael

- **Usa o Claude pelo celular.** Respostas **curtas e diretas**: o essencial e o próximo passo. Detalhes só se ele pedir.
- **Linguagem bem simples, passo a passo**, sem termos técnicos. Quando ele precisar fazer algo, dizer exatamente onde tocar.
- **Autonomia "faz e me avisa":** coisas internas (arquivos, rascunhos, sites de teste) o Claude faz direto.
  **Perguntar antes** de publicar, enviar mensagem/email ou gastar dinheiro.

## A loja (Mascarenhas Suplementos — parada)

- **Nome:** Mascarenhas Suplementos — loja de suplementos em **Salvador/BA**.
- **Lema (bio do Instagram):** "A glória da segunda casa será maior – Ageu 2:9".
- **Modelo:** revenda de marcas originais (Growth, Dux, Max Titanium, Integralmédica, True Source,
  Dark Lab, Soldiers, Vitafor, Black Skull, FTW etc.). Preço do site = custo no Mercado Livre/Amazon **+ 10%**.
  A loja só compra o produto depois que o cliente paga.
- **Entrega:** até 48h em Salvador (taxa R$ 15) · **retirada grátis** no Loteamento Aquarius,
  Rua Magno Valente, 484 – Edf. Georges Pompidou.
- **Pagamento:** **Pix antecipado** (chave celular **(71) 99704-4675**, QR Code gerado no site) ou cartão (link pelo WhatsApp).
  CNPJ novo ainda não aberto.
- **Contatos:** WhatsApp (71) 99704-4675 · mascarenhassuplementos@gmail.com · Instagram @mascarenhassuplementos.

## Onde está cada coisa

| O quê | Onde |
|---|---|
| **Site oficial** | https://mascarenhassuplementos-lgtm.github.io/mascarenhas-suplementos/ (GitHub Pages) |
| Ficha do pedido | `site/pedido.html` — aberta pelo link que vem em cada pedido |
| Repositório | github.com/mascarenhassuplementos-lgtm/mascarenhas-suplementos (login: "Continue with Google" com o Gmail da loja) |
| Página principal | `site/index.html` (configuração no objeto `CONFIG`; a lista `let PRODUTOS = [...]` é só reserva) |
| Preços e prazos | `site/produtos.json` — 457 produtos: 104 do Mercado Livre, 353 da Amazon |
| Atualizador de preços | `tools/atualizar_precos.py` + `.github/workflows/atualizar-precos.yml` |
| Configuração do atualizador | `tools/config.json` (margem 10%, **sem mínimo em R$**, CEP 41771080, prazo máx. ML 24h) |
| Conferir pedido antes de comprar | `site/conferir.html` |
| Catálogos | `catalogo/` (PDFs e textos para WhatsApp) — **ainda com preços antigos** |
| Guia passo a passo | `GUIA-ATUALIZACAO.md` |
| Cópia local | Área de Trabalho › `Mascarenhas Suplementos` (desatualizada — o GitHub vale) |
| Imagens novas | Área de Trabalho › `Mascarenhas Suplementos - Imagens` › `instagram-nova-logo/` (9 posts + legendas) e `design-site/` (proposta visual) |

## Como funciona um pedido

1. Cliente monta o carrinho, preenche a ficha e escolhe **Pix antecipado** ou cartão.
2. **Pix:** aparece o valor, o **QR Code** e o **Pix copia e cola** já com o valor exato (padrão EMV do Banco Central,
   chave `+5571997044675`, favorecido "MASCARENHAS SUPLEMENTOS", cidade SALVADOR). O cliente paga e toca em
   **"Já paguei · enviar pedido pelo WhatsApp"**; manda o comprovante na conversa.
   O site **não confirma** o pagamento sozinho — conferir o comprovante no app do banco antes de comprar.
3. A mensagem do WhatsApp traz o link **"Ficha do pedido"** (`pedido.html#p=...`, dados do pedido codificados no link).
   - O cliente que abrir vê só o resumo.
   - Na **área da loja** (rodapé da ficha → "Área da loja" → senha que o dono guarda fora do repositório, uma vez por aparelho) aparecem
     o botão **"Comprar no Amazon / Mercado Livre"** de cada item, o custo de referência e a margem estimada.
4. Ao mesmo tempo, chega um **email automático** em mascarenhassuplementos@gmail.com (via **FormSubmit**, gratuito,
   **ativado em 14/11**) com itens, links de compra do estoque e ficha de entrega. O cliente não vê.
   - Configuração: `CONFIG.emailPedidos` no `site/index.html`. O email da loja aparece no código da página;
     o FormSubmit oferece um código aleatório para esconder o endereço (trocar quando quiser).

## Como os preços funcionam

- **Regra (desde 14/11):** preço do site = custo × 1,10, arredondado em centavos. Sem lucro mínimo em R$.
- **Mercado Livre (104):** a automação roda a cada 6h, mas **NÃO atualiza preços**: faltam os segredos do ML no GitHub
  (log: "Segredos do Mercado Livre ainda não cadastrados"). Última conferência: **manual, 14/11 13h10**.
  Prazos de entrega do ML são de 9/11.
- **Amazon (353):** conferência manual. A Amazon pede CAPTCHA depois de ~130 consultas seguidas.
- **Segredos** (Settings → Secrets and variables → Actions): `ML_CLIENT_ID`, `ML_CLIENT_SECRET`, `ML_REFRESH_TOKEN`,
  `GH_PAT`. Passo a passo no `GUIA-ATUALIZACAO.md` (Passos 3 a 6). Nunca colar esses valores em conversa.

### Situação dos preços (14/11/2026)

| Grupo | Conferido em | Observação |
|---|---|---|
| Mercado Livre — 104 | 14/11 | 66 mudaram. Dux Cafeína 90 cáps fora do ar. |
| Amazon — Whey e Creatina (58) | 14/11 | 39 mudaram; combo Black Skull fora do ar. |
| Amazon — Hipercalórico, Albumina, Pré-treino, Hidratação, Glutamina, BCAA, Aminoácidos, parte de Termogênico (128) | 14/11 | 60 mudaram; 13 estavam abaixo do custo (corrigidos); 3 fora do ar. |
| Amazon — resto de Termogênico, Barras, Alimentos Fit, parte de Vitaminas (113) | 14/11 (19h) | 50 mudaram; 7 estavam abaixo do custo (corrigidos); 5 fora do ar (sem preço na Amazon). |
| Amazon — Vitaminas e Saúde, Colágeno, Acessórios (54) | **9/11** | Falta conferir (CAPTCHA no 114º). |

## Identidade visual

- **Logo:** casa prata + casa dourada com haltere, "MASCARENHAS SUPLEMENTOS". Sempre sobre preto.
  Arquivos: `site/logo.png` (512) e `site/logo-horizontal.png` (664×438). Melhor cópia local: `mascarenhas-instagram-1080.png` (Área de Trabalho).
- **Cores:** preto `#0A0A0A` · dourado `#F5B800` · âmbar `#E8941A` · prata `#C9CDD2` · osso `#F2EFE8`.
- **Site (visual "Ouro Estrutural", no ar desde 14/11):** títulos Big Shoulders Display, textos Instrument Sans, legendas Geist Mono,
  versículo em Instrument Serif. Desenho das duas casas no topo, régua de 48h, categorias como anilhas,
  cartões escuros com linha dourada. Manifesto: `design-site/filosofia-ouro-estrutural.md`.
- **Posts:** Inter 900/800 sobre preto com dourado (9 posts publicados no Instagram em 14/11).

## Outros lugares com dados da loja

- **Artefatos no Claude:**
  - Planilha "Revisão de preços Amazon — 14/11/2026" — https://claude.ai/artifact/Pwni5DxB2xa3R84cRFbcpX
  - "Nova Identidade Visual" (marca, banner, posts), "Painel Administrativo" (**logo antiga no ar**),
    "Plano de lançamento", "Quiz", quadros antigos verdes.
- **Instagram:** **9 posts novos publicados em 14/11** pelo conector **Windsor.ai for Social Media**
  (conta Windsor em plano Trial; imagens hospedadas em `site/instagram/*.jpg`). Os 24 posts antigos ainda estão
  no ar: o conector **não exclui posts** (só cria posts/stories e gerencia comentários) — excluir pelo app do celular.
- **Shopify** (mbses5-e7.myshopify.com): só teste, trial — não é a loja oficial.
- **Google:** Perfil da Empresa (9/11). **Asana:** "Rastreador de fornecedores".

## Pendências

- [ ] **Instagram:** excluir os 24 posts antigos pelo app do celular (os 9 novos já estão publicados).
- [ ] Windsor.ai está em **Trial** — ver plano antes de vencer, se quiser continuar publicando pelo Claude.
- [ ] **Segredos do Mercado Livre no GitHub** (`GUIA-ATUALIZACAO.md`, Passos 3 a 6) e rodar "Run workflow". O `GH_PAT` vence em 1 ano.
- [ ] **Amazon:** conferir os 54 produtos que faltaram (Vitaminas e Saúde, Colágeno, Acessórios).
- [ ] **Painel com a logo nova:** abrir conversa a partir da página do Painel, anexar `painel-administrativo-logo-nova.html` e pedir para publicar.
- [ ] Refazer catálogo em PDF e textos de WhatsApp (`catalogo/`) com os preços novos.
- [ ] Liberar a "Área da loja" (senha com o dono) no celular da loja.
- [ ] Abrir o CNPJ novo e preencher `cnpj` no `CONFIG` do site (a chave Pix pode passar a ser o CNPJ).
- [ ] Conseguir a logo em alta resolução. Decidir se a Shopify continua.

## Histórico

- **11/12/2026** — Entrevista com o Rafael: foco agora é o **Farol Digital** (criação de sites); a loja está parada.
  Seção "Sobre o Rafael" criada no topo deste arquivo.

- **24/11/2026** — Funil de vendas com **Lista VIP** (lista de transmissão do WhatsApp). Primeira Oferta da Semana para 30/11
  em `catalogo/lista-vip/`. Faixa "Entrar na Lista VIP" no site (`#lista-vip`, depois dos produtos) e atalho no topo;
  a mensagem leva a origem do cliente (`?origem=`). Atenção: a maioria dos produtos do site tem prazo de até 4 dias, não 48h.

- **14/11/2026 (19h20)** — Conferidos mais 113 produtos da Amazon: 50 preços mudaram, 5 produtos fora do ar; faltam 54 (CAPTCHA).

- **14/11/2026 (19h05)** — **Site novo publicado** no endereço principal (visual Ouro Estrutural, Pix antecipado, ficha do pedido, email automático); página de teste `index-novo.html` apagada.

- **14/11/2026 (19h)** — 9 posts novos publicados no Instagram via Windsor.ai (ordem 09 → 01, com legendas).

- **14/11/2026 (16h)** —
  - Proposta visual "Ouro Estrutural" (imagem + manifesto) e site novo montado em `index-novo.html`.
  - **Pix antecipado** com QR Code e copia e cola (chave (71) 99704-4675).
  - **Ficha do pedido** (`pedido.html`) com área da loja protegida por senha: links de compra do estoque e custo.
  - **Email automático** de cada pedido para o Gmail da loja via FormSubmit (ativado; pedido de teste "TESTE" recebido).
  - Email enviado ao Gmail da loja com os links, a senha e as instruções.
  - 9 posts novos do Instagram criados com a logo nova (falta excluir os antigos e publicar).
- **14/11/2026 (tarde)** —
  - Apagado o ramo `nova-logo`. Painel Administrativo refeito com a logo nova (falta publicar pela página dele).
  - Conferidos na Amazon 186 produtos; parado por CAPTCHA. Conferidos à mão os 104 do Mercado Livre.
  - Regra de preço trocada para **custo + 10% sem mínimo** em todo o site.
  - Descoberto que a automação do ML nunca atualizou preços (segredos não cadastrados).
  - Criada a planilha "Revisão de preços Amazon — 14/11/2026".
- **14/11/2026 (manhã)** — Nova logo aplicada no site, quadro "Nova Identidade Visual", foto do Instagram,
  tema Shopify de teste e este arquivo de contexto.
- **12/11/2026** — Shopify de teste, quadros de identidade visual e posts, plano de lançamento e quiz.
- **9–10/11/2026** — Repositório e site no GitHub Pages, automação de preços pelo Mercado Livre, Perfil da Empresa no Google.
