---
name: ucc-precificacao
description: Precifica um cliente no modelo UCC (Unidade de Cobrança Coral). Dimensiona as unidades, custeia com o coeficiente de telecom medido, compara contra as âncoras e produz primeiro uma PLANILHA interna para aprovação e, depois de aprovada, a PROPOSTA para o cliente. Use quando aparecer deal novo, repactuação, ou quando alguém pedir "quanto cobrar" de uma carteira.
---

# Precificação UCC

Duas etapas, nesta ordem, **sempre**:

| Etapa | Saída | Para quem | Contém custo/margem? |
|---|---|---|---|
| **1 · Planilha** | `.md` de planilha | Interno (Gui) | **Sim** |
| **2 · Proposta** | `.md` de proposta | Cliente | **Nunca** |

**A etapa 2 só acontece depois de aprovação explícita da etapa 1.** Não escreva proposta junto
com a planilha, nem "já deixando pronta". O número muda na revisão — é a regra, não a exceção.

---

## Etapa 1 — Planilha

### Colete as entradas antes de calcular

**Bloqueantes** (sem elas, não cote — pergunte):

| Entrada | Por quê |
|---|---|
| **Base de CPFs** | Dimensiona as unidades |
| **Régua de tentativas/dia** | É o parâmetro mais pesado: dirige telecom **e** capacidade |
| **Canais contratados** | Define quais linhas de acionamento existem |

**Importantes** (assuma e escreva a premissa se não souber):

| Entrada | Default se ausente |
|---|---|
| Cadência de texto por canal | Só voz (`--wa 0 --sms 0 --email 0`) e mensageria cobrada à parte |
| Telefones por CPF | 1,0 — **e avise**: o discador capeia por linha, então 1,6 telefones consomem 60% mais régua |
| Mix de aging | Sem ele, a modalidade híbrida fica fora |
| Qualidade do mailing | É risco, não preço — registre |

### Rode a calculadora

**A conta sai do script. Nunca faça a aritmética na mão nem "de cabeça".**

```bash
python3 scripts/ucc_calc.py --cpfs 12000 --regua 4 --wa 1 --sms 2 --email 0 \
        --cliente "Nome" --saida planilha.md
```

Opcionais: `--telefones 1.6` · `--realizacao 0.8` · `--preco 8000` ·
`--recuperacao 117530 --fee-variavel 6.27` (liga o bloco de custo por R$ 1 recuperado) ·
`--sem-banda` (a banda de execução entra por default) · `--sem-escada` (a escada de régua também
entra por default) · `--voz-piso 44.4 --voz-gamma 1.0` (as duas premissas da resposta à discagem).
· `--compart-modelo aberto --captura 34` (carteira disputada: o custo é integral, a recuperação é
fração). O **desconto no principal** entra por faixa no JSON (`desconto` em % e `meta_base_valor`
= `liquida` | `face`). O **colchão de acordos** entra com `colchao` em R$ por faixa no JSON +
`--colchao-meses` e `--colchao-efic` — sem as duas últimas o saldo fica declarado e **fora** da conta.
**Escopo por faixa**: `"fora": true` no JSON tira a faixa do dimensionamento, do custo e da
recuperação, e a planilha lista o que ela carregaria. **Série de entradas**: `--entradas
"2600,2900,3100,…"`. **Declaração**: `--produtos` e `parcelas`/`entrada_pct` por faixa.

**Deriva o preço do custo em vez de fixá-lo** com `--alvo 20` (margem alvo em %). Com `--alvo 0`
sai o equilíbrio exato. Cada carteira tem o seu preço, porque cada uma custa diferente.

**Imposto: 6,55% sobre a nota** (ISS 2,90% + PIS 0,65% + COFINS 3,00%; CSLL e IRPJ zerados na
nota), sem degrau, desde 16/12/2026. Os 16,33% do Lucro Presumido e o adicional de IRPJ foram
aposentados. `--receita-base` segue aceito, mas hoje não muda o preço.

```bash
python3 scripts/ucc_calc.py --cpfs 12000 --regua 4 --wa 1 --sms 2 \
        --alvo 20 --receita-base 62500 --cliente "Nome" --saida planilha.md
```

Se o deal tem implantação ou posição humana: `--setup 60000 --setup-meses 12` (amortiza) e
`--pas 1 --pa-custo 10000` (transbordo). Os dois entram como **capacidade**.

### Abra a carteira por faixa de atraso sempre que o credor mandar o aging

```bash
python3 scripts/ucc_calc.py --faixas scripts/faixas_exemplo.json \
        --regua 3 --wa 5 --sms 2 --email 1 --alvo 20 --cliente "Nome" --saida planilha.md
```

Com `--faixas` a base sai da soma das faixas (o `--cpfs` é ignorado) e a planilha ganha duas
seções: **Merecimento por faixa** e a **DRE** com a receita variável da tabela do credor.

O JSON é uma lista; cada faixa precisa de **`cpfs` e `carteira`**, e aceita `meta` (recuperação
**observada** daquela faixa sobre a carteira dela, em %), `aliq` (alíquota do credor, em %) e
cadência própria (`regua`/`wa`/`sms`/`email`, que herdam o contrato quando ausentes). Modelo em
`scripts/faixas_exemplo.json`; o contrato de referência está em `scripts/faixas_referencia.json`.

⛔ **`cpfs` por faixa é obrigatório e o script recusa sem ele.** O aging costuma vir só com saldo
em R$, e o custo escala com CPF — ratear os CPFs proporcionalmente ao saldo assume ticket médio
uniforme, que o próprio aging desmente (na Cayena o ticket varia 4× entre faixas). **Peça ao
credor.**

⚠️ A **meta é a observada, nunca a declarada**. Meta declarada infla o variável no papel e, num
modelo com gatilho, crava o ajuste no piso todo mês.

⛔ **Toda cotação com faixas vai com DOIS cenários de cadência, lado a lado** (regra do Gui, 16/12/2026): o
**fixo** (a cadência do contrato, `--wa/--sms/--email` por CPF/mês, igual em toda faixa) e o **medido** (a cadência
por faixa da Bull, abaixo). A planilha abre com a seção *Os dois cenários de cadência* sempre que houver `--faixas`:
unidades, mensageria, custo, preço por UCC, os três jeitos de cobrar e a margem dos dois. Não escolha um e esconda o
outro; a proposta ao cliente também leva os dois quando houver faixas.

**Cadência de texto medida por faixa** (`--cadencia-medida`, desde 16/12/2026; exige `--faixas`). Troca WhatsApp,
RCS e e-mail de cada faixa pela cadência medida na Bull: o canal entra onde o acordo direto já paga a mensagem
(custo por R$ 1 pago até R$ 1,00), na dose que a Bull praticou. Hoje dá WhatsApp ativo em todas as faixas (1,4 por
CPF/mês em 01-30 caindo a 1,0 em 181-360), RCS só em 01-30 (6,2) e e-mail em nenhuma. A faixa é lida do nome
(`<30`, `01-30`, `211-360`, `>360`); acima de 360 a cadência é extrapolada e a planilha diz. As elasticidades de corte
ficam desligadas nesse modo. É **atribuição** medida em consignado CLT: escreva isso na planilha e não leve como
garantia ao cliente. Tabela e regra em `CADENCIA_MEDIDA` no `ucc_calc.py`; fonte em
`projetos_coral/comercial/INVENTARIO_Dados_Canais_Texto.md` §4.

⚠️ As elasticidades do corte de cadência (WhatsApp 3,0% · SMS 1,0% · e-mail 0,2% da recuperação
por toque removido) são **premissa**, não medição nossa — ajuste com `--elast-wa` e afins se o
credor tiver número próprio, e diga na planilha que é premissa.

### Leia a saída com estes olhos

0. **Comece pela ficha de entrada.** Ela diz o que veio do credor, o que **nós** assumimos e o
   que falta. Preço sobre entrada assumida não é errado — é condicional, e a condição vai escrita
   na proposta. Entrada faltando é pergunta ao credor, não arredondamento.
1. **A restrição ativa diz o que precisa ceder.** Se o preço fura a âncora ou o teto por R$ 1
   recuperado, é esse número que tem de mudar — não o próximo desconto. Se quem manda é a margem
   alvo, a folga impressa é o espaço real de desconto.
2. **A banda de execução é o risco que fica do nosso lado.** Num contrato de valor fixo, régua
   realizada no teto e mailing com mais telefones por CPF podem virar o sinal da margem. A
   planilha imprime os três cenários com o **mesmo preço** — não três preços.
3. **Telecom é coeficiente, não assinatura da unidade.** O fixo de R$ 1.500/unidade foi
   aposentado em 14/09/2026 — a planilha traz uma linha de telecom só, `0,137 × tentativa
   esperada`. Contrato assinado antes disso foi precificado pelo fixo; ao repactuar, refaça a conta.
4. **Se o equilíbrio por unidade passar do preço**, o deal nasce negativo. Não maquie: reduza
   cadência, reduza régua, ou reprecifique.
5. **Folga até a âncora de R$ 12.000** é o espaço que existe para margem, desconto e variação de
   intensidade. Folga curta significa que não cabe desconto por volume.
6. **Merecimento decide escopo antes de decidir preço.** A coluna **R$ por R$ 1 recuperado**
   põe custo e recuperação na mesma linha. Faixa com recuperação zero levando fatia grande do
   custo não é problema de preço — é pergunta ao credor sobre por que ela está no escopo (na
   Cayena, 82% do custo em faixas que devolvem nada).
7. **Cortar cadência por faixa é ordens de grandeza melhor que cortar por canal na base inteira.**
   O rodapé do merecimento imprime quanto se destrói por R$ 1 economizado; acima de R$ 1 o corte
   destrói mais do que gera.
8. **Carteira compartilhada não divide o custo.** Em mar aberto discamos a base inteira e a
   recuperação é disputada: só a parte que fechamos vira a nossa variável. Tratar mar aberto como
   exclusiva superestima o híbrido na proporção dos concorrentes, com o custo igual. A captura é
   **entrada**, não conta — a partição igual entre assessorias nunca foi medida, e a ficha marca
   como lacuna quem declara aberto e deixa 100%.
9. **Desconto no principal só abate se a taxa for de face.** A taxa que o credor informa pode já
   ser líquida (R$ recebido ÷ carteira) ou de face. Abater de uma taxa já líquida desconta duas
   vezes; não abater de uma taxa de face superestima pelo tamanho do desconto — numa faixa de 40%,
   40% de erro nos dois sentidos. Por isso cada faixa declara `meta_base_valor`, como já declara o
   denominador.
10. **Colchão de acordos parte a recuperação em duas.** Parcela de acordo já firmado chega
   discando ou não. Dentro da meta, ela infla o gatilho, faz o merecimento creditar à discagem o
   que a discagem não produziu, e cobra alíquota sobre acordo de outra assessoria. Com o colchão
   informado, a perda de cadência e a escada de régua só mordem o **acionável**, e a variável passa
   a ser sobre a recuperação **NOVA**. O merecimento ganha a coluna `R$ por R$ 1 NOVO` — a leitura
   de esforço — sem trocar a do credor. ⚠️ Peça a eficiência **em R$**, não por contagem: na nossa
   operação o cumprimento é 17,6% em R$ contra 31,8% por contagem.
11. **Escopo por faixa se marca, não se apaga.** Tirar a faixa do arquivo tira junto a
   comparação, que é o que a decisão precisa. Com `"fora": true` ela sai da conta e continua na
   planilha com o que carregaria — na Cayena, marcar as cinco faixas acima de 60 dias leva a
   cotação de 2 unidades a **1**, de R$ 15.791 a **R$ 4.237** de custo, com a **mesma
   recuperação**. ⚠️ O custo listado da faixa fora é **só acionamento**: capacidade é degrau do
   contrato inteiro.
12. **A série de entradas é o que a média esconde.** A conta usa a média; a série diz o pico. Com
   dispersão acima de 30%, dimensionar pela média subdimensiona no mês cheio — e a planilha
   escreve isso. A série também confere contra a entrada digitada por faixa.
13. **Discar mais e discar menos têm dono diferente.** A escada de régua move as duas pontas —
   custo e recuperação — e imprime o Δ para o credor e o Δ para a Coral no mesmo degrau. Com o
   variável inativo ou cadastrado só em faixas que recuperam zero, subir a régua é ganho inteiro
   do credor e custo inteiro nosso; é o conflito de incentivo do corte de cadência, com o sinal
   trocado. ⚠️ A resposta da recuperação à discagem é **transplantada** da nossa operação de voz
   (piso espontâneo 44,4%, retorno proporcional até 10 tentativas) para a recuperação observada na
   operação do credor — é a premissa de maior alavanca da seção, e vai escrita.
14. **O tributo é 6,55% sobre a nota, sem degrau** (desde 16/12/2026). A planilha imprime a
   alíquota efetiva do contrato; se aparecer outra coisa, o dict `P` saiu do que o modelo diz.

### Registre a cotação junto

```bash
python3 scripts/ucc_calc.py --cpfs 12000 --regua 4 --wa 1 --sms 2 --alvo 20 \
        --cliente "Nome" --registrar --cotacoes-dir <projetos_coral>/comercial/cotacoes \
        --decisao "o que ficou decidido, ou o que está aberto"
```

Grava `<cliente>_<AAAA-MM-DD>.md` com as entradas, o que saiu, o que foi **assumido** e a foto
do dicionário de parâmetros do dia.

⛔ **O parâmetro é a parte que envelhece em silêncio.** O contrato de referência foi assinado
quando a unidade tinha 3.000 CPFs e hoje roda as unidades 20% acima do tamanho — o que ficou
registrado foi "2 unidades", que a essa altura não quer dizer nada.

Para conferir depois:

```bash
python3 scripts/ucc_calc.py --reler <projetos_coral>/comercial/cotacoes/nome_2026-09-14.md
```

Roda as **mesmas entradas** com os parâmetros de hoje, lista o que se moveu e reprecifica. Sai com
**código 1** quando a cotação não se reproduz. Se um contrato assinado não se reproduz, é o
contrato que está fora do modelo — não o modelo que está errado.

### Entregue assim

Poste a planilha e, em no máximo cinco linhas, diga: quantas unidades, qual margem pela medição,
qual o maior risco, e o que você precisa que seja decidido. Sem repetir a tabela em prosa.

---

## Etapa 2 — Proposta (só depois de aprovada)

### A proposta é GERADA, não escrita à mão

```bash
python3 scripts/ucc_calc.py --cpfs 12000 --regua 4 --wa 1 --sms 2 --email 0 --alvo 20 \
        --proposta --cliente "Nome" --validade "30 dias" --saida proposta.md
```

`--modalidade hibrido` troca o bloco de investimento pelo fixo + tabela do credor por faixa.

**Sai do mesmo objeto que gerou a planilha.** Reescrever à mão a partir dela é como o número
diverge: alguém arredonda, alguém copia a versão anterior, e a premissa deixa de bater com o
preço que ela sustenta.

**Duas recusas, não avisos** — o script não escreve o arquivo:

- ⛔ **Vazamento da conta interna.** Confere o texto contra o vocabulário proibido (custo,
  margem, tributo, âncora, nome de tabela, de ferramenta e de fornecedor) **e** contra os
  valores da conta formatados como aparecem na planilha. Preço e total passam: são a oferta.
- ⛔ **Híbrido cujo variável nunca ativaria.** Se nenhuma faixa tem alíquota **e** recuperação
  observada ao mesmo tempo, a tabela de êxito é decorativa e o contrato é de valor fixo com
  enfeite. Já aconteceu no contrato de referência e o furo apareceu depois de assinado. Na
  Cayena a recusa dispara: a alíquota cobre 61+ e a recuperação inteira está em 1-60.

### Regras invioláveis

- ⛔ **Nenhum custo, nenhuma margem, nenhum break-even.** A proposta diz preço e escopo.
- ⛔ **Nenhum identificador técnico** — sem nome de tabela, de fornecedor, de ferramenta interna ou
  UUID. Proveniência, quando precisar citar, é "base oficial da operação".
- ⛔ **Nada de estrutura de custo por linha.** O cliente compra a unidade, não o rateio dela.
- ✅ **As premissas vão escritas**, com régua, cadência e telefones por CPF. Sem isso a variação de
  intensidade vira risco nosso e a conversa de reajuste não tem onde se apoiar.

### Estrutura

1. **O que a unidade entrega** — contato, inteligência, operação, infra. Sem preço ainda.
2. **Dimensionamento** — a base do cliente, quantas unidades, e por quê.
3. **Investimento** — preço por unidade × unidades. Modalidade escolhida.
4. **Premissas** — régua, cadência, canais, telefones/CPF. É a seção que protege os dois lados.
5. **O que está fora** — setup, onboarding, transbordo humano, canais não contratados.
6. **Próximos passos.**

### Tom

Aplique `projetos_coral/estilo/GUIA_DE_ESCRITA.md`. Direto, sem vício de IA, sem tríade retórica,
sem travessão de suspense.

---

## Modalidades

**A — Valor fixo.** Mesmo valor todo mês. Serve para carteira nova, sem histórico para calibrar meta.

**B — Híbrido com gatilho.** Fixo da UCC (100%, sempre) **+** a variável que o credor já pratica.
O gatilho de ±15% incide **na alíquota** de cada faixa de atraso, nunca no R$.

```
fatura = fixo_UCC + Σ_faixa ( recuperado × alíquota × (1 + ajuste) )
```

- **É soma, não MAX.**
- **A meta é a OBSERVADA**, nunca a declarada pelo cliente. Meta em cima de aspiração comercial
  deixa o gatilho cravado no piso todo mês, o que é desconto fixo e não gatilho.
- **Desempenho e gatilho são eixos diferentes** e se multiplicam: 20% acima da meta com alíquota
  15% maior dá +38% na variável, não +35%.
- Só ofereça B com histórico de recuperação por faixa. Sem isso, não há meta defensável.

**C — Os três jeitos de cobrar da planilha padrão** (`--arquetipos`, desde 16/12/2026). Partem do
preço fixo do motor e o repartem de três jeitos: **100% fixo** · **híbrido** (`--fixo-pct`, default
50%, e o resto vira variável com `--upside-hibrido`, default 20%) · **100% variável**
(`--upside-variavel`, default 50%). A variável é repartida entre as faixas pelo custo de cada uma e
vira fee sobre a recuperação informada. A planilha mostra o fee por faixa, o total na meta, o R$
por R$ 1 recuperado e a **recuperação mínima** (fração da informada) para a receita pagar custo e
imposto.

```
python3 scripts/ucc_calc.py --faixas faixas.json --regua 4 --wa 2 --sms 3 --email 1 \
        --alvo 20 --arquetipos --cliente "Nome" --saida planilha.md
```

- Precisa de `--faixas` com a taxa de recuperação de cada faixa (o `meta` do JSON). Sem
  recuperação, a seção mostra só o 100% fixo.
- A tabela de fee é **derivada do nosso custo**; a do modelo B é a do credor. Não confundir.
- Faixa que custa e não recupera não tem fee: a parte dela fica descoberta e a planilha avisa.
  Fee acima de 30% também é avisado — é faixa pedindo escopo menor, não preço.

---

## Guardrails

1. **Nunca precifique só pelo fixo.** A unidade cheia empata por construção: o preço da UCC é
   recuperação do custo de tê-la ligada. A margem vem do acionamento ou do gatilho.
2. **Não venda unidade acima de 2.500 CPFs.** Cada 500 a mais tiram ~8 pontos de margem.
3. **Confira o teto de custo por R$ 1 recuperado** que o credor pratica antes de somar fixo +
   variável. Referência de mercado: R$ 0,30.
4. **Desconto por volume tem justificativa** (o compartilhado dilui) mas só fecha 100% a 100.000
   CPFs. Não entregue a diluição antes de ela existir.
5. **Mudou parâmetro?** Atualize `projetos_coral/comercial/UCC_Modelo_Remuneracao.md` **primeiro**,
   depois o dicionário `P` em `scripts/ucc_calc.py`. Constante duplicada sem sincronizar já causou
   drift neste repo.

---

## Lacunas — declare sempre, não esconda

O script já imprime estas na planilha. Repita as relevantes na conversa:

- ⚠️ **Setup, onboarding e transbordo humano entram com valor que VOCÊ informa**, não medido.
  A referência de R$ 10.000 por posição é tabela de mercado (o que a Cayena paga à Verso), não
  medição nossa. Zerados por default — se o deal tem implantação ou posição, informe.
- ⛔ **Prazo, reajuste, ramp-up e churn** — sem série histórica.
- ⛔ **Escada de desconto por volume** — existe a justificativa, não existe o degrau.
- ⚠️ **Mensageria** vem de tabela de fornecedor, não de medição própria: a operação que medimos é
  predominantemente de voz. É a maior linha variável e a menos calibrada.

---

## Documentos de apoio

| Doc | Para quê |
|---|---|
| `projetos_coral/comercial/UCC_Modelo_Remuneracao.md` | **Fonte de verdade** do modelo: parâmetros, histórico, furos |
| `projetos_coral/comercial/UCC_Precificacao_Referencia.md` | A referência de bolso: parâmetros com origem, checklist de carteira |
| `projetos_coral/estilo/GUIA_DE_ESCRITA.md` | Tom de qualquer texto que sai daqui |
