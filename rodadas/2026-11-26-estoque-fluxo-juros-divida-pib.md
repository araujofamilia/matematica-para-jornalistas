# Estoque contra fluxo, juros compostos, dívida e PIB

**Rodada de 26 de novembro de 2026.** Calculadora correspondente na planilha:
aba [**"16. Estoque, fluxo e dívida/PIB"**](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit?gid=11466958), em uso desde 11 de dezembro de 2026.

---

## O conceito em linguagem simples

**Estoque** é quanto existe acumulado numa data. **Fluxo** é quanto entra ou sai num período.

A conta de luz de novembro é fluxo; o total que você deve à distribuidora é estoque. O saldo da
poupança é estoque; o depósito do mês é fluxo. Em contas públicas, a **dívida** é estoque (quanto o
governo deve hoje) e o **déficit** é fluxo (quanto faltou no ano).

Por que isso derruba matéria: os dois não se somam, não se comparam direto e não se leem com a mesma
régua. Um estoque não tem período; um fluxo não existe sem período declarado. Quando a frase não diz
"em setembro de 2026" para o estoque, ou "acumulado em 12 meses" para o fluxo, o número perde
sentido sem que o leitor perceba.

**A razão dívida sobre PIB** é a armadilha, porque ela divide um estoque por um fluxo: quanto o
governo deve numa data, dividido pelo que o país produz em um ano. Não é fatia de bolo. Dizer "a
dívida é 83% do PIB" quer dizer "o governo deve o equivalente a dez meses de tudo o que o Brasil
produz", e não "o governo já gastou 83% de algo".

Daí vem a melhor pergunta de pauta deste tema: essa razão **pode cair sem que um centavo de dívida
seja pago**, porque basta o denominador crescer. E **pode subir sem gasto novo nenhum**, porque
basta o estoque render juros.

**Juros compostos** são juros que incidem sobre juros, e é o motor que liga o fluxo ao estoque. Se o
governo não paga os juros, eles entram no estoque e no ano seguinte rendem juros também. É por isso
que a pergunta decisiva nessa cobertura é a comparação entre **duas taxas na mesma unidade**: o juro
real que o governo paga e o crescimento real da economia. O jargão escreve isso como "r contra g".
Em português: se o dinheiro que o governo deve cresce mais rápido do que o país cresce, a razão
dívida sobre PIB sobe sozinha, mesmo que o governo não gaste um real a mais. Se o país cresce mais
rápido que o juro, ela cai sozinha.

**A fórmula que fecha a conta**, e é a única deste tema que vale decorar:

> Resultado primário que estabiliza a dívida = dívida sobre PIB × (juro real menos crescimento real)
> ÷ (1 mais o crescimento real)

Em símbolos: **s = d × (r − g) ÷ (1 + g)**, com s = primário sobre PIB, d = dívida sobre PIB,
r = juro real, g = crescimento real. "Resultado primário" é o que o governo arrecada menos o que
gasta **antes** de pagar juros.

Lido em português: para a dívida parar de subir, a sobra que o governo faz antes dos juros tem de
cobrir a diferença entre o que a dívida rende e o que o país cresce.

**Exemplo de bolso.** Uma família deve R$ 50 mil (estoque) e ganha R$ 5 mil por mês (fluxo).
"A dívida é 10 vezes a renda" usa a renda mensal. "A dívida é 83% da renda anual" usa a renda de 12
meses. Mesma família, mesma dívida, dois números completamente diferentes. Nenhum dos dois está
errado; errado é publicar um dos dois sem dizer qual.

---

## Conta-modelo, com dado de fonte pública primária

**Fonte:** Banco Central do Brasil, Sistema Gerenciador de Séries Temporais (SGS), série **13762**,
Dívida Bruta do Governo Geral em percentual do PIB. Consulta de 26 de novembro de 2026 pelo endereço
`https://api.bcb.gov.br/dados/serie/bcdata.sgs.13762/dados?formato=json&dataInicial=DD/MM/AAAA&dataFinal=DD/MM/AAAA`

Valores obtidos:

| Mês de referência | DBGG, % do PIB |
|---|---|
| novembro de 2022 | 72,95 |
| **dezembro de 2022** | **71,68** |
| janeiro de 2023 | 71,38 |
| **agosto de 2026** | **82,93** |
| **setembro de 2026** | **82,95** |

### Conta 1, ponto percentual não é por cento

```
Variação de dezembro de 2022 a setembro de 2026:
  82,95 - 71,68 = 11,27 pontos percentuais

Variação relativa no mesmo intervalo:
  82,95 / 71,68 - 1 = 0,1572  ->  15,72%

E 10% de 71,68 seriam:
  0,10 × 71,68 = 7,17 pontos
```

Os três números descrevem o mesmo fato e **não são intercambiáveis**. "Subiu mais de 10 pontos" está
correto. "Subiu mais de 10%" estaria correto também, mas diria outra coisa (na verdade subiu quase
16%). "Subiu 10 pontos, ou seja 10%" está errado.

### Conta 2, o estoque e o PIB implícito, como teste de plausibilidade

Se uma matéria publica um valor em reais **e** o percentual do PIB, a divisão revela o PIB que a
fonte usou, e serve de teste de ordem de grandeza em dez segundos:

```
R$ 11.100 bilhões de dívida bruta, dados como 82,9% do PIB:
  11.100 / 0,829 = R$ 13.390 bilhões de PIB implícito

R$ 9.400 bilhões de dívida líquida, dados como 70,0% do PIB:
  9.400 / 0,700 = R$ 13.429 bilhões de PIB implícito
```

Os dois batem em cerca de **R$ 13,4 trilhões**, que é a ordem de grandeza do PIB brasileiro de 12
meses em 2026. Quando a divisão dá um número fora dessa faixa, ou o valor está errado, ou o
percentual está errado, ou os dois usam **janelas diferentes**.

### Conta 3, a armadilha do denominador, que é o erro mais difícil de pegar

Duas frases podem estar as duas certas e ainda assim não se comparar:

```
Déficit acumulado de janeiro a setembro, R$ 90,1 bi, dado como 0,89% do PIB:
  90,1 / 0,0089 = R$ 10.124 bilhões de PIB implícito

Déficit acumulado em 12 meses, R$ 70,1 bi, dado como 0,52% do PIB:
  70,1 / 0,0052 = R$ 13.481 bilhões de PIB implícito

Razão entre os dois denominadores:
  13.481 / 10.124 = 1,332
E 12 / 9 = 1,333
```

O primeiro divide nove meses de déficit pelo PIB **dos mesmos nove meses**. O segundo divide doze
meses de déficit pelo PIB de doze meses. **As duas contas estão certas.** Comparar 0,89% com 0,52%
como se fossem a mesma régua é que está errado. Exercício de dez segundos para a redação: divida o
valor em reais pelo percentual e veja qual PIB sai.

### Conta 4, a dívida estabiliza? (r contra g)

Aplicando a fórmula com a dívida bruta em torno de 83% do PIB:

```
s = d × (r - g) ÷ (1 + g)

d = 83%, g = 2,5% (crescimento real), r = 4,25% (juro real):
  s = 0,83 × (0,0425 - 0,025) ÷ 1,025 = 1,42% do PIB

mesmo caso com r = 4,50%:
  s = 0,83 × (0,0450 - 0,025) ÷ 1,025 = 1,62% do PIB

mesmo caso com r = 8,50% (juro real mais próximo do de 2026):
  s = 0,83 × (0,0850 - 0,025) ÷ 1,025 = 4,86% do PIB
```

**É esta a conta que checa qualquer declaração de autoridade sobre "estabilizar a dívida".** A mesma
dívida, o mesmo crescimento, e a exigência **mais que triplica** só pela taxa de juros. Por isso a
pergunta de apuração é sempre: *com que juro real e com que crescimento?* Sem as duas premissas, a
frase não é verificável.

**Fonte primária brasileira para conferir essa conta pronta:** o Relatório de Acompanhamento Fiscal
(RAF) da Instituição Fiscal Independente do Senado publica, edição a edição, o primário que
estabiliza a dívida junto com a hipótese de juro real que usou. No RAF 117, de outubro de 2026: com
juro real de 5,0% ao ano, o primário necessário é 2,1% do PIB; com 6,1%, vai a 2,9% do PIB.

### Conta 5, o denominador que encolhe, e por que importa fora do Brasil também

```
Dívida total de US$ 237,5 bilhões, dada como 242% do PIB:
  237,5 / 2,42 = US$ 98,1 bilhões de PIB

Se o PIB dobrasse para US$ 200,9 bilhões e o estoque de dívida
ficasse PARADO:
  237,5 / 200,9 = 118% do PIB
```

A razão cairia de 242% para 118% **sem que um centavo de dívida fosse pago**. É o mecanismo mais
contraintuitivo deste tema, e o mais útil em pauta: metade da "melhora" viria do denominador. O
inverso também vale, e é como razões de dívida explodem em economias que encolhem.

### Conta 6, soma de fluxos longos não é um estoque

Quando uma manchete traz uma cifra enorme que resulta de somar muitos anos:

```
Pacote de corte de gastos de novembro de 2024, anunciado como
"economia de R$ 327 bilhões de 2025 a 2030".

Período somado de 2025 a 2030:
  2030 - 2025 + 1 = 6 anos

Tabela do governo, em R$ bilhões (soma exata: 326,9):
  2025  30,5
  2026  41,2
  2027  49,2
  2028  57,5
  2029  68,6
  2030  79,9

Média por ano:
  326,9 / 6 = R$ 54,5 bilhões

Mas a parcela cresce:
  79,9 / 30,5 = 2,6
ou seja, o último ano vale 2,6 vezes o primeiro, e o primeiro
fica em pouco mais da metade da média.
```

A tabela é do Poder Executivo, reproduzida na
[nota da Consultoria de Orçamentos do Senado de 4 de dezembro de 2024](https://www2.senado.leg.br/jspui/bitstream/id/864020/1/NI_medidas_fortalecimento_regra_fiscal.pdf).
A imprensa publicou R$ 30,6 bilhões, R$ 41,3 bilhões e o total de R$ 327 bilhões, que são
arredondamentos da mesma tabela.

**A pergunta de apuração em cinco palavras: esse número é de que ano?** Se a resposta for "de 2025 a
2030", a cifra que interessa ao leitor é a de cada ano, e a média anual quando a tabela não existir.

**A segunda pergunta: é soma simples ou valor presente?** Aqui é soma simples: cada ano entra pelo
valor cheio. Valor presente é outra conta. Cada parcela futura é encolhida por uma taxa (a taxa de
desconto) antes de entrar na soma, porque dinheiro de daqui a décadas vale menos que o de hoje. É como
perguntar quanto seria preciso guardar hoje para pagar uma conta de 2099. Numa cifra a valor presente,
dividir pelo número de anos não dá o que sai do caixa por ano: peça à fonte a taxa de desconto e os
valores ano a ano.

*Atualização de 1º de janeiro de 2027: o exemplo desta conta era a estimativa de que o novo teto do
MEI elevaria o déficit atuarial da Previdência em até R$ 98 bilhões, de 2027 a 2099 (cálculo de
Rogério Nagamine Costanzi, publicado na imprensa em 6 de novembro de 2026). A fonte informa que essa
cifra é valor presente, e o texto a dividia por 73 anos como se fosse soma simples. A conta foi
trocada por uma soma simples de verdade. O erro foi apontado por um colega jornalista, na revisão
das fórmulas da planilha.*

### Conta 7, períodos de durações diferentes não se comparam direto

```
Investimento somado em três tecnologias, cada um em % do PIB:
  IA        2025 a 2032 =  8 anos -> 3,6% do PIB
  internet  1996 a 2003 =  8 anos -> 1,1% do PIB
  ferrovias 1870 a 1890 = 21 anos -> 2,2% do PIB

Ao ano:
  3,6 / 8  = 0,450% do PIB por ano
  1,1 / 8  = 0,138% do PIB por ano
  2,2 / 21 = 0,105% do PIB por ano

Comparando ao ano:
  IA / internet  = 3,27 vezes  (igual ao número bruto, porque os dois têm 8 anos)
  IA / ferrovias = 4,30 vezes  (e NÃO 1,64 vez, como o número bruto sugere)
```

Dividir uma soma de 8 anos e uma soma de 21 anos pelo mesmo tipo de denominador e pôr os dois lado a
lado é o erro mais comum deste tema. **Sempre normalize por ano antes de comparar.**

### Conta 8, variação absoluta contra variação composta

```
Um estoque que vai de 20 para 30 trilhões entre 2017 e 2022 (5 anos):
  +10 trilhões, média de 2,00 trilhões por ano
  taxa composta: (30/20) ^ (1/5) - 1 = 8,45% ao ano

E de 30 para 40 trilhões entre 2022 e 2026 (4 anos):
  +10 trilhões, média de 2,50 trilhões por ano
  taxa composta: (40/30) ^ (1/4) - 1 = 7,46% ao ano
```

Em valor absoluto por ano o ritmo **acelerou** (2,5 contra 2,0). Em taxa composta o ritmo **caiu**
(7,46% contra 8,45%). As duas leituras são verdadeiras e levam a manchetes opostas. Qual das duas
vai para o título é decisão editorial, não matemática, e por isso precisa ser consciente.

---

## Referências acadêmicas

### Internacionais

- Seiferling, Mike. "Apples, oranges and lemons: public sector debt statistics in the 21st century".
  *Financial Innovation*, v. 6, 2020. DOI
  [10.1186/s40854-020-00193-2](https://doi.org/10.1186/s40854-020-00193-2)
  Base inédita com a cobertura de dívida pública em dez jornais britânicos de 2008 a 2018. Não há
  viés sistemático de veículo: o problema é de nomenclatura, porque "dívida nacional", "dívida do
  governo" e "dívida do setor público" são tratados como sinônimos sem o ser.

- Dippelsman, Robert J.; Dziobek, Claudia H.; Gutierrez Mangas, Carlos A. "What Lies Beneath: The
  Statistical Definition of Public Sector Debt". FMI / SSRN, 2017. DOI
  [10.2139/ssrn.3022048](https://doi.org/10.2139/ssrn.3022048)
  Com dados de 61 países, mostra que a razão dívida sobre PIB do mesmo país na mesma data vai de 40%
  a mais de 100% conforme a definição usada.

- Maier, Scott R. "Numbers in the News: a mathematics audit of a daily newspaper".
  *Journalism Studies*, v. 3, n. 4, 2002. DOI
  [10.1080/1461670022000019191](https://doi.org/10.1080/1461670022000019191)
  Auditoria de cerca de 2 mil matérias: quase metade envolve cálculo, matéria com conta ganha
  destaque, e um novo tipo de erro numérico aparecia a cada dois dias, quase sempre de matemática
  elementar.

- Harrison, Steven. "Journalism and Numeracy in Context: Four Case Studies". *Numeracy*, v. 14,
  n. 2, 2021. DOI
  [10.5038/1936-4660.14.2.1371](https://doi.org/10.5038/1936-4660.14.2.1371)
  Quatro estudos de caso, com a observação histórica de que a exigência de o jornalista **calcular**
  é recente: no jornalismo financeiro antigo o número chegava tabulado de uma agência e era impresso
  sem processamento editorial.

- Barchas-Lichtenstein, Jena; Voiklis, John e outros. "Number Soup: Case Studies of Quantitatively
  Dense News". *Journalism Practice*, 2022. DOI
  [10.1080/17512786.2022.2099954](https://doi.org/10.1080/17512786.2022.2099954)
  As frases mais carregadas de número são as gramaticalmente mais complexas e quase nunca vêm com
  explicação do método. Cunha o termo "numerismo", a crença de que o número fala por si.

- Stango, Victor; Zinman, Jonathan. "Exponential Growth Bias and Household Finance".
  *The Journal of Finance*, v. 64, n. 6, 2009. DOI
  [10.1111/j.1540-6261.2009.01518.x](https://doi.org/10.1111/j.1540-6261.2009.01518.x)
  Nomeia o "viés de crescimento exponencial", a tendência de achatar uma curva de juros compostos
  numa reta ao pensar de cabeça. Quem tem mais viés toma mais empréstimo e poupa menos.

- Schonger, Martin; Sele, Daniela. "Intuition and exponential growth: bias and the roles of
  parameterization and complexity". *Mathematische Semesterberichte*, v. 68, 2021. DOI
  [10.1007/s00591-021-00306-7](https://doi.org/10.1007/s00591-021-00306-7)
  O viés é muito menor quando o crescimento é comunicado por **tempo de duplicação** em vez de taxa,
  e persiste mesmo em público escolarizado e consciente dele. Recomendam a regra de 72 (divida 72
  pela taxa em por cento para obter o tempo aproximado de duplicação). É evidência experimental para
  uma decisão de redação.

### Nacionais

- Campos, Eduardo; Cysne, Rubens Penha. "A time-varying fiscal reaction function for Brazil".
  *Estudos Econômicos (São Paulo)*, v. 49, n. 1, 2019. DOI
  [10.1590/0101-41614911ecr](https://doi.org/10.1590/0101-41614911ecr)
  Mede quanto o governo aperta o resultado primário quando a razão dívida sobre PIB sobe, deixando o
  coeficiente variar no tempo. Conclusão: a frase "a dívida é insustentável" precisa de data e de
  janela, não de adjetivo.

- Instituição Fiscal Independente (IFI), Senado Federal. *Relatório de Acompanhamento Fiscal (RAF)
  nº 117*, outubro de 2026.
  [www12.senado.leg.br/ifi/pdf/raf117_out2026.pdf](https://www12.senado.leg.br/ifi/pdf/raf117_out2026.pdf)
  Fonte primária brasileira da fórmula de estabilização, em números: com juro real de 5,0%, o
  primário necessário é 2,1% do PIB; com 6,1%, vai a 2,9%.

- Banco Central do Brasil, Dstat e Difin. "Patrimônio Financeiro Líquido do Governo Geral".
  *Nota Técnica do Banco Central* nº 50, maio de 2019.
  [bcb.gov.br/content/publicacoes/notastecnicas/NT_50_Dstat_Difin_maio_2019.pdf](https://www.bcb.gov.br/content/publicacoes/notastecnicas/NT_50_Dstat_Difin_maio_2019.pdf)
  O documento brasileiro que separa estoque de fluxo com todas as letras, seguindo o manual de
  estatísticas fiscais do FMI, e faz a reconciliação entre os dois, que é a conta que quase nunca
  aparece na matéria.

- Silveira, Luciana Hiromi Yamada da. *Literacia matemática e prática jornalística: o que o jornal
  revela sobre o que o jornalista sabe*. Tese de doutorado, Universidade de São Paulo, 2016. DOI
  [10.11606/T.48.2016.tde-18102016-143529](https://doi.org/10.11606/T.48.2016.tde-18102016-143529)
  A referência nacional que mede o problema: falta de literacia matemática produz erro na notícia e
  limita a checagem. Fecha com o que o curso de jornalismo deveria ensinar sobre número em contexto.

- Pereira, Jamile Ulisses; Terra, Fabio. "Narrativas e política econômica: a construção da agenda
  fiscal na mídia jornalística no período 2010-2015". *Brazilian Journal of Political Economy*,
  v. 45, n. 3, 2025. DOI
  [10.1590/0101-31572025-3719](https://doi.org/10.1590/0101-31572025-3719)
  Analisa 1.706 textos de Valor, Folha e Estadão: a perspectiva ortodoxa passa de 60% da cobertura
  em todos os filtros usados. Evidência quantitativa de que o enquadramento fiscal dominante não é
  neutro, o que justifica buscar contraditório **técnico** e não apenas político.

- Mazzi, Lucas Carato; Hartmann, Andrei Luís Berres; Pessoa, Cristiane Azevedo dos Santos.
  "Educação Financeira e Justiça Social: reflexões no âmbito da Educação Matemática".
  *Bolema*, v. 38, e240044, 2024. DOI
  [10.1590/1980-4415v38a240044](https://doi.org/10.1590/1980-4415v38a240044)
  Crítica à educação financeira individualista, que ensina a pessoa a se organizar e cala sobre
  salário baixo e desigualdade. Base para tratar juros compostos como problema político, e não como
  exercício de planilha.

- Maurício, Patrícia; Morais, Larissa. "Jornalismo econômico e capital financeiro: dissecando a
  simbiose". *Anais do 48º Congresso Brasileiro de Ciências da Comunicação (Intercom)*, Vitória,
  2025.
  [sistemas.intercom.org.br](https://sistemas.intercom.org.br/pdf/submissao/nacional/23/0704202517320868683a48961ea.pdf)
  Análise da cobertura do pacote fiscal de novembro de 2024, com atenção ao tratamento da distinção
  entre déficit total e déficit primário.

**Nota sobre a bibliografia nacional.** Ela existe e é boa, mas está partida em dois mundos que
quase não se citam: a matemática da dívida está em economia, e a crítica ao uso jornalístico do
número está em comunicação e em educação matemática. Trabalho brasileiro que pegue a conta da
dívida e mostre o erro específico da imprensa ao contá-la não foi localizado nesta rodada.

---

## A calculadora correspondente

Aba **"16. Estoque, fluxo e dívida/PIB"** da planilha "Matemática para jornalistas", com quatro
blocos:

- **A) Razão sobre o PIB: qual PIB a fonte usou?** Entram o valor em reais, o percentual do PIB
  publicado e um PIB de 12 meses de referência. Saem o PIB implícito na conta da fonte, a janela
  desse PIB em meses, um aviso quando ela não é de 12 meses e quanto vale, em reais, um ponto
  percentual do PIB.

- **B) Ponto percentual contra por cento.** Entram dois percentuais; saem, lado a lado, a diferença
  em pontos percentuais e a variação relativa em por cento.

- **C) Cifra somada em muitos anos.** Entram ano inicial, ano final, cifra total e uma hipótese de
  crescimento da parcela; saem os anos somados, a média anual, o valor do primeiro e do último ano e quantas
  vezes a parcela cresce no período.

- **D) A dívida estabiliza? (r contra g).** Entram dívida sobre PIB, juro real, crescimento real e
  primário realizado; saem o primário que estabiliza pela fórmula s = d × (r − g) ÷ (1 + g), a
  diferença contra o realizado, e a trajetória da razão em 5 e em 10 anos.

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
