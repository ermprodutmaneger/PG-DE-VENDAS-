# Auditoria de conversão — ZeikNem

> Avaliação feita em 31 de agosto de 2026, a partir da landing page que estava no repositório. Não use números inventados, depoimentos fictícios ou contagens regressivas sem uma data real.

## Diagnóstico direto

A página anterior tinha uma base visual boa: carregava rápido, deixava o preço claro e mostrava recursos específicos. Ela, porém, transmitia mais **“landing feita para vender rápido”** do que **“produto confiável que vale a pena testar”**. Para um aluno (e principalmente para o responsável que pode pagar), isso pesa muito.

Os problemas que mais podiam derrubar a conversão eram:

1. **Nenhuma medição de funil no arquivo.** Não havia Meta Pixel, Google tag, TikTok Pixel, eventos nem repasse de UTMs. Sem isso, “não vendeu” pode significar: anúncio não trouxe gente qualificada, a página não gerou clique, o checkout travou, o pagamento foi abandonado ou a venda aconteceu e não foi atribuída.
2. **O carrossel era automático e parecia uma simulação.** Ele trocava antes de a pessoa conseguir ler, tinha texto pequeno em celular e não provava o produto real. Movimento por si só não é prova.
3. **Excesso de promessa e urgência.** “10 minutos por dia bastam”, comparação com um cursinho de R$ 2.400 e a âncora “de R$ 97” podem soar exagerados para um produto de R$ 14,99. O contador também usava uma data específica para o ENEM sem uma fonte visível. Isso aumenta a suspeita, em vez de a confiança.
4. **Faltavam elementos de segurança.** Não havia explicação clara e honesta da estimativa de redação, nem transparência suficiente sobre limites do produto. Também não havia prova social verificável, canal de suporte, política de privacidade ou regra de reembolso visível.
5. **O valor percebido estava desalinhado.** `109 questões` é uma quantidade real e útil, mas é pequena se o site vende a ideia de “arsenal completo” ou de substituto de cursinho. É melhor posicionar o ZeikNem como um apoio prático para criar rotina e revisar, sem inflar a promessa.

## O que foi alterado na página

- Reescrevi a primeira dobra para vender um benefício crível: **uma rotina de estudo que cabe no dia**, em vez de prometer aprovação ou que 10 minutos sozinhos resolvem tudo.
- Retirei a âncora `R$ 97`, o contador e comparações agressivas que não tinham comprovação na página.
- Troquei o carrossel automático por uma **prévia manual, com abas**: Redação, Questões e Matemática. A pessoa escolhe o que quer ver, o texto fica mais legível e o componente funciona por teclado.
- Mantive os recursos que já estavam anunciados, mas deixei explícito que a nota de redação é **uma estimativa educativa**, e não uma nota oficial.
- Organizei a oferta para mostrar, antes do checkout, o que a pessoa recebe, como recebe e que não existe mensalidade.
- Removi o `target="_blank"` dos CTAs para reduzir uma troca desnecessária de aba no caminho de compra.
- Mantive o checkout Sunize e passei a preservar `utm_*`, `fbclid`, `gclid`, `ttclid` e outros identificadores de anúncio quando a pessoa vai para ele.
- Incluí eventos no `dataLayer`:
  - `view_item` quando a landing é aberta;
  - `begin_checkout` quando qualquer CTA é clicado, com a posição do botão em `cta_location`.
- Como a política escolhida foi de 7 dias, incluí a **garantia de 7 dias** na oferta e no FAQ, sem prometer aprovação.
- Deixei uma configuração segura para Meta Pixel, WhatsApp e e-mail no final do HTML. O Pixel Meta informado foi adicionado e só carrega depois de consentimento explícito; os contatos só aparecem quando dados reais forem preenchidos.

A nova página **não inventa** testemunhos, número de alunos, desconto ou contato de suporte. Isso é proposital: só inclua essas informações quando puder comprová-las.

## A parte que ainda precisa ser configurada: rastreamento real

O Pixel Meta informado foi colocado na landing e só carrega depois que a pessoa aceita a medição no aviso de cookies. Depois do consentimento, a página envia `PageView` e `ViewContent`; quando a pessoa clica em um CTA, envia `InitiateCheckout` com valor `14.99` e moeda `BRL`.

Ainda falta a etapa decisiva:

1. **Venda aprovada não pode ser disparada pela landing.** Configure o evento `Purchase` na confirmação de pagamento da Sunize, em webhook, integração oficial ou página de obrigado que só abra depois de um pagamento aprovado. Ele deve disparar uma única vez, com valor `14.99` e moeda `BRL`.
2. Evite duplicidade: se o checkout da Sunize já envia eventos Meta/CAPI, não instale uma segunda marcação de `Purchase` por GTM ou script manual.
3. Teste uma compra real ou de teste antes de escalar: abra uma URL com UTM, aceite a medição, clique em um CTA, confira se a UTM chegou ao checkout, veja os eventos em **Test Events** no Gerenciador de Eventos da Meta e confirme que a compra aprovada gera apenas um `Purchase`.
4. Caso depois use Google Ads ou TikTok, faça o mapeamento dos eventos do `dataLayer` em um GTM com consentimento adequado à LGPD:
   - `view_item` → visualização da página/produto;
   - `begin_checkout` → início do checkout.

Exemplo para testar o repasse de atribuição:

```text
https://seu-dominio/0288.html?utm_source=meta&utm_medium=paid_social&utm_campaign=redacao_v1&utm_content=video_a
```

Depois do clique, o checkout deve continuar contendo esses parâmetros antes do `#` da URL.

> Se o checkout Sunize não aceitar parâmetros de campanha ou não tiver integração de purchase, use a documentação/suporte da Sunize para definir o método correto. Não marque `Purchase` no clique do botão: isso faz o gerenciador contar abandono como venda.

## Como descobrir onde a campanha está vazando

Não mexa em anúncio, página, checkout e preço todos no mesmo dia. Primeiro monte esta sequência no seu painel:

```text
Impressão → clique no anúncio → visualização da landing → begin_checkout → pagamento iniciado → Purchase aprovado
```

| O que aparece nos dados | Onde investigar primeiro |
| --- | --- |
| Poucos cliques no anúncio | Criativo, promessa, público e posicionamento do anúncio. A landing ainda não é o gargalo. |
| Cliques, mas quase ninguém abre a landing | Página lenta, link errado, carregamento mobile ou rastreamento quebrado. |
| Aberturas da página, mas poucos `begin_checkout` | Incompatibilidade entre anúncio e primeira dobra, falta de confiança/prova, oferta pouco clara. |
| Muitos `begin_checkout`, mas nenhuma venda | Checkout, Pix/cartão, preço percebido, entrega/acesso, ou rastreamento de `Purchase` ausente. |
| Há pagamentos na Sunize, mas nenhum `Purchase` no anúncio | Integração de compra/atribuição está faltando ou duplicada/incorreta. |

Antes de concluir que “o app não presta”, olhe o volume. Com poucas dezenas de visitas qualificadas, uma venda zero ainda pode ser variação normal; o importante é localizar em qual etapa as pessoas saem.

## Próximas melhorias que mais tendem a ajudar

### Prioridade 1 — faça antes de colocar mais verba

- **Teste o checkout inteiro no celular.** Confira Pix, cartão, redirecionamento, texto de entrega e se o link de acesso chega de fato. Faça isso como se fosse um aluno novo.
- **Coloque um vídeo real de 15–30 segundos acima da oferta.** Grave a tela do app: tirar foto da redação, abrir o resultado e responder uma questão. Um vídeo simples e verdadeiro converte melhor que mockup bonito.
- **Troque a prévia demonstrativa por 3 screenshots reais** quando tiver as imagens: resultado da redação, questão comentada e trilha de matemática. Não edite números ou resultados para parecer melhor.
- **Adicione confiança operacional real:** e-mail/WhatsApp de suporte, nome/empresa responsável, política de privacidade e regra de reembolso correta. Use apenas dados e políticas que você realmente cumpre.
- **Configure o `Purchase` aprovado na Sunize** e confirme se há apenas um evento por pagamento.

### Prioridade 2 — depois que houver dados

- Peça a 3–5 primeiros usuários uma resposta curta e autorizada: qual era a dificuldade, o que usaram e o que mudou. Publique apenas depoimentos reais, com contexto e permissão.
- Crie dois criativos alinhados com a página e teste **uma variável por vez**:
  - ângulo redação: “Tire foto da sua redação e veja o que revisar nas competências do ENEM.”
  - ângulo rotina: “Não sabe o que estudar hoje? Faça um treino curto no celular e volte amanhã.”
- Envie cada anúncio para uma página/coerência correspondente. Um anúncio que fala só de redação deve abrir uma primeira dobra focada em redação, não em quinze recursos de uma vez.
- Depois de validar demanda, aumente a profundidade percebida do produto: mais questões comentadas, exemplos de correção e conteúdo atualizado valem mais que mais efeitos visuais.

## Checklist de publicação

- [ ] Subir a nova `0288.html` no mesmo endereço que recebe os anúncios.
- [ ] Confirmar que todos os CTAs levam ao checkout correto.
- [ ] Abrir no iPhone/Android e testar abas, FAQ e barra fixa.
- [ ] Testar UTMs no checkout.
- [ ] Instalar/configurar GTM ou pixels com consentimento apropriado.
- [ ] Disparar `Purchase` somente depois do pagamento aprovado.
- [ ] Inserir vídeo/screenshot reais do produto.
- [ ] Inserir suporte, privacidade e reembolso verdadeiros.
- [ ] Só então comparar criativos/públicos com orçamento controlado.

## Leitura honesta da oferta

O preço baixo pode ser uma boa porta de entrada, mas também pode acender “isso é bom demais para ser verdade”. A nova página responde a isso com transparência e clareza. A prova que falta não é mais texto de venda: é **produto real em uso, entrega funcionando e rastreamento mostrando onde está o gargalo**.
