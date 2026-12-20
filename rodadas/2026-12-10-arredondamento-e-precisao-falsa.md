# Arredondamento e precisão falsa

*Rodada de 10 de dezembro de 2026. Matemática para jornalistas, Prof. Artur Araújo, Jornalismo da
PUC-Campinas.*

Camada didática da rodada. Os casos com veículo nomeado e os veredictos ficam fora: aqui está o
raciocínio, a conta-modelo com dado de fonte pública primária, as referências e a calculadora
correspondente.

---

## 1. O conceito, em linguagem simples

**Arredondamento** é cortar dígitos de propósito. **Precisão falsa** (também chamada de precisão
espúria, ou precisão aparente) é o contrário: publicar dígitos que o método que produziu o número não é
capaz de sustentar. Os dois são o mesmo problema visto de lados opostos, e a pergunta é única:
**quantos algarismos este número aguenta?**

**Algarismo significativo** é o dígito que carrega informação. Em "8.291 reais o metro quadrado", os
quatro dígitos são significativos se o levantamento consegue mesmo distinguir 8.291 de 8.292. Se não
consegue, e um índice feito de anúncios na internet não consegue, os dois últimos dígitos são enfeite.

### A conta de cabeceira: a resolução da amostra

A conta mais útil do tema cabe numa linha: **1 dividido pelo tamanho da amostra** diz quanto vale, em
pontos percentuais, uma única pessoa.

| Tamanho da amostra | Vale um respondente | Casas decimais que o percentual sustenta |
|---|---|---|
| 100 | 1,00 ponto | nenhuma |
| 106 | 0,94 ponto | nenhuma |
| 341 | 0,29 ponto | nenhuma (o número inteiro, sim) |
| 1.000 | 0,10 ponto | uma, no limite |
| 10.000 | 0,01 ponto | uma com folga |

Com 106 respondentes, um percentual publicado como "75,47%" é, na verdade, **80 pessoas de 106**, ou
**três em cada quatro**. A segunda casa decimal vale 1 centésimo de ponto, quando o menor passo possível
na amostra é 94 centésimos: a casa decimal é 94 vezes menor que a menor variação que a pesquisa consegue
detectar.

### Por que isso não é preciosismo

A objeção natural é que arredondar perde informação. O experimento de Nguyen, Hofman e Goldstein (2022),
com 1.047 participantes, mostra o contrário: quem leu a versão arredondada de um número de notícia
(40 mil) acertou de memória **68%** das vezes, contra **49%** de quem leu o número cheio (41.282), e
acertou **60%** das estimativas contra **27%**. São 19 e 33 pontos percentuais de diferença. **Arredondar
na matéria não é descuido: é o que faz o leitor guardar e usar o número.**

### A régua, em quatro linhas

1. **Dois dígitos efetivos** (Ehrenberg, 1977): arredonde para os dois algarismos que de fato variam
   naquele tipo de dado. Vale para tabela de apresentação, não para o registro bruto.
2. **A regra dos quatro** (Cole, 2015): dois algarismos significativos quando o primeiro dígito não nulo
   é 4 ou mais; três quando é 1, 2 ou 3. Cole a propõe para razão de risco; serve de régua geral.
3. **A casa do erro padrão** (Clymo, 2019): numa média, o último dígito significativo fica na mesma casa
   do primeiro ou do segundo dígito não nulo do erro padrão.
4. **Dígito contado a partir de 1,0** (Efird, 2021): em medida de efeito (razão de risco, razão de
   chances), conte o significativo em relação a 1,0, não em casas decimais fixas.

### A regra de ouro da propagação

**O resultado de uma conta não pode ter mais algarismos significativos que o menos preciso dos
insumos.** Um orçamento de "10 milhões de dólares" tem **um** algarismo significativo; corrigido pela
inflação, ele não pode virar "18,2 milhões" (três), e sim "cerca de 18 milhões".

### Três checagens para o roteiro de apuração

1. **A resolução da amostra.** Diante de qualquer percentual com casa decimal, pergunte o tamanho da
   amostra e divida 1 por ele. Se o resultado for maior que a casa decimal publicada, a casa não
   existe.
2. **O teste de reprodutibilidade.** Pegue os dois números que o texto publica e refaça o percentual que
   ele publica. Se não bater, não acuse ninguém: calcule de volta a base compatível. Você acabou de
   descobrir o número que a fonte não divulgou.
3. **A coerência da conversão.** Quando a fonte publica a mesma grandeza em duas ou três unidades,
   converta todas para uma só e veja se fecham.

### E uma advertência, que é a mais importante de todas

**O problema nunca é a quantidade de dígitos; é a quantidade de dígitos que o método sustenta.** Um
provento deliberado em R$ 3.800.000.000,00 exatos, dividido por um número exato de ações, pode e deve
ser publicado com nove casas decimais: não é medição, não é estimativa, não é amostra, é aritmética de
contrato. Quem sai da aula achando que casa decimal é sempre suspeita aprendeu a regra errada.

---

## 2. Conta-modelo, com dado de fonte pública primária

**Fonte:** IBGE, divulgação do Produto Interno Bruto de 2025, em 3 de março de 2026.
https://agenciadenoticias.ibge.gov.br/agencia-sala-de-imprensa/45968-pib-cresce-2-3-em-2025-e-fecha-o-ano-em-r-12-7-trilhoes.html

**O que a fonte publica:** PIB de 2025 em **R$ 12,7 trilhões**, alta de **2,3%** no ano, e PIB per capita
de **R$ 59.687,49**.

### Passo 1. Quantos algarismos cada número tem?

- R$ 12,7 trilhões: **três** algarismos significativos (1, 2 e 7).
- 2,3%: **dois**.
- R$ 59.687,49: **sete**.

Já aí há uma incoerência de apresentação na própria fonte: um per capita com sete significativos
calculado a partir de um PIB divulgado com três.

### Passo 2. A população implícita

12.700.000.000.000 dividido por 59.687,49 é igual a **212.774.905 habitantes**, ou seja, cerca de
**212,8 milhões**.

### Passo 3. A propagação, que é o ponto da aula

O PIB divulgado em "R$ 12,7 trilhões" cobre, na verdade, qualquer valor entre **R$ 12,65 e R$ 12,75
trilhões**. Divida as duas bordas pela mesma população de 212,8 milhões:

- borda de baixo: 12.650.000.000.000 dividido por 212.800.000 é igual a **R$ 59.445**;
- borda de alto: 12.750.000.000.000 dividido por 212.800.000 é igual a **R$ 59.915**.

**A faixa do per capita é de cerca de R$ 470**, só por conta do arredondamento do PIB. Os centavos do
"R$ 59.687,49" descrevem uma precisão de **1 centavo** dentro de uma faixa de **47 mil centavos**.

### Passo 4. O número honesto

Por dois dígitos efetivos: **R$ 60 mil**. Pela regra dos quatro (primeiro dígito 5, portanto dois
significativos): também **R$ 60 mil**. Com três significativos, **R$ 59,7 mil**, ainda publicável. "R$ 59.687,49" é defensável só no
documento técnico, onde é o quociente exato das duas séries que o próprio instituto fecha.

**Para o aluno refazer:** repita os quatro passos com a divulgação do PIB do ano seguinte, e depois com
o PIB do seu estado. O resultado é sempre o mesmo e sempre surpreende.

### Exercício 2, coerência de conversão

Um release oficial de agência espacial, de dezembro de 2009, publicou a temperatura de uma cratera
lunar nas três escalas ao mesmo tempo: **26 kelvin, menos 416 graus Fahrenheit e menos 249 graus
Celsius**. Converta as três, com lápis e papel, para a mesma unidade, e diga qual delas está fora de
lugar.

Gabarito: a conversão de kelvin para Celsius é exata e não tem margem (basta subtrair 273,15). Então
26 K são menos 247,15 graus Celsius; menos 416 graus Fahrenheit são menos 248,89 Celsius, ou 24,26
kelvin; e menos 249 Celsius são 24,15 kelvin. **O par Fahrenheit e Celsius fecha entre si, e o kelvin é
o discrepante.** O resíduo é de 1,85 grau. Um litografado da mesma instituição, publicado cinco anos
depois, traz para o mesmo lugar um segundo trio em que **nenhum** dos três valores fecha com os outros
dois.

**Moral do exercício:** a precisão falsa nem sempre é produzida por quem escreve a matéria. Muitas vezes
ela é **transportada** da fonte oficial, com fidelidade exemplar. A checagem não termina quando se
descobre que o número foi copiado certo.

---

## 3. Referências

### Internacional

- **Ehrenberg, A. S. C.** "Rudiments of Numeracy". *Journal of the Royal Statistical Society, Series A
  (General)*, v. 140, parte 3, p. 277 a 297, 1977. (Identificador estável a confirmar: JSTOR 2344922.)
  A origem da regra dos dois dígitos efetivos.
- **Cole, Tim J.** "Too many digits: the presentation of numerical data". *Archives of Disease in
  Childhood*, v. 100, n. 7, p. 608 a 609, 2015. https://doi.org/10.1136/archdischild-2014-307149
  A regra dos quatro, com tabela de precisão por tipo de estatística.
- **Nguyen, Huy A.; Hofman, Jake M.; Goldstein, Daniel G.** "Round Numbers Can Sharpen Cognition". *CHI
  Conference on Human Factors in Computing Systems*, ACM, 2022.
  https://doi.org/10.1145/3491102.3501852
  A evidência experimental de que número redondo é lembrado e usado melhor.
- **Clymo, R. S.** "How many of the digits in a mean of 12.3456789012 are worth reporting?". *BMC
  Research Notes*, v. 12, artigo 148, 2019. https://doi.org/10.1186/s13104-019-4175-6
  A precisão da média é ditada pelo erro padrão.
- **Maier, Scott R.** "Numbers in the News: A Mathematics Audit of a Daily Newspaper". *Journalism
  Studies*, v. 3, n. 4, p. 507 a 519, 2002. https://doi.org/10.1080/1461670022000019191
  A auditoria matemática que fundou o gênero, com a categoria do número nu.
- **Barchas-Lichtenstein, Jena; Voiklis, John; Attaway, Bennett; Santhanam, Laura; Parson, Patti;
  Thomas, Uduak Grace; Isaacs-Thomas, Isabella; Ishwar, Shivani; Fraser, John.** "Number Soup: Case
  Studies of Quantitatively Dense News". *Journalism Practice*, 2022.
  https://doi.org/10.1080/17512786.2022.2099954
  230 notícias e 9.504 orações codificadas: a notícia densa em número quase nunca diz como o dado foi
  produzido.
- **Harrison, Steven.** "Journalism and Numeracy in Context: Four Case Studies". *Numeracy*, v. 14, n. 2,
  artigo 2, 2021. https://doi.org/10.5038/1936-4660.14.2.1371
- **Brand, Robert.** "The numbers game: A case study of mathematical literacy at a South African
  newspaper". *Communicatio*, v. 34, n. 2, p. 210 a 221, 2008.
  https://doi.org/10.1080/02500160802456155
  Auditoria de um diário: 40% dos textos com número, 28% desses com erro de fato.
- **Efird, Jimmy T.** "Goldilocks Rounding: Achieving Balance Between Accuracy and Parsimony in the
  Reporting of Relative Effect Estimates". *Cancer Informatics*, v. 20, 2021.
  https://doi.org/10.1177/1176935120985132

### Nacional

- **Gehlen, Marco Antônio.** "Jornalismo de (im)precisão: o conhecimento matemático e a apuração de
  números". Tese de doutorado, PUCRS, 2016. https://tede2.pucrs.br/tede2/handle/tede/7001
  73% dos estudantes e 60% dos jornalistas dizem não gostar de matemática, enquanto 82% dos
  profissionais escrevem com números com frequência.
- **Silveira, Luciana Hiromi Yamada da.** "Literacia matemática e prática jornalística". Tese, USP,
  2016. https://doi.org/10.11606/T.48.2016.tde-18102016-143529
- **Gehlen, Marco Antônio.** "Amostragem e inferência nas pesquisas em jornalismo". Anais do XV
  Congresso de Ciências da Comunicação na Região Sul, Intercom, Palhoça, 2014.
- **Andrade, Ana Paula Rangel de; Matta, Ludmila Gonçalves da; Farias, Patrícia Silveira de.** "A
  linguagem matemática como ferramenta de comunicação". *Revista Conexão Comunicação e Cultura*, v. 20,
  n. 40, p. 43 a 68, 2021. https://doi.org/10.18226/21782687.V20.N40.03
- **Cecco, Bruna Larissa; Bernardi, Luci Teresinha Marchiori dos Santos.** "Reflexões sobre o conceito
  de literacia matemática". *Educação Matemática Pesquisa*, v. 26, n. 1, p. 568 a 592, 2024.
  https://doi.org/10.23925/1983-3156.2024v26i1p568-592
- **Cruz, António; Filipe, Eduarda; Almeida, Guilherme de; Valadares, Jorge; Pellegrino, Olivier.**
  "Medições e incertezas de medição: um contributo baseado nas convenções e resoluções internacionais".
  *Caderno Brasileiro de Ensino de Física*, v. 26, n. 1, p. 125 a 135, 2009.
  https://doi.org/10.5007/2175-7941.2009v26n1p125

**Lacuna registrada:** sobre arredondamento, algarismos significativos ou precisão falsa **em texto
jornalístico**, não localizamos nada brasileiro. Existe literatura brasileira sobre o manejo de números
pelo jornalista, e literatura brasileira de ensino de ciências sobre algarismos significativos. As duas
não se cruzam.

---

## 4. Calculadora correspondente

Aba [**"21. Arredondamento e precisão falsa"**](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit?gid=947896449) da planilha *Matemática para
jornalistas*, em uso desde 11 de dezembro de 2026, com cinco blocos:

- **A, quantas casas este número aguenta:** aplica as réguas de Ehrenberg, Cole e Clymo e devolve o corte de
  cada uma.
- **B, resolução da amostra:** quanto vale um respondente, quantas casas a amostra sustenta, o numerador
  inteiro implícito do percentual publicado e a frase pronta em frequência natural.
- **C, reconstrução da base oculta:** dado o número arredondado e o percentual publicado, devolve o
  percentual que os números publicados produzem, a diferença e a faixa de valores exatos compatíveis.
- **D, coerência de conversão:** recebe a mesma temperatura em kelvin, Celsius e Fahrenheit, converte
  tudo para uma escala e aponta a discrepante.
- **E, fechamento de 100 e propagação:** soma de percentuais com aviso de arredondamento, e a faixa do
  resultado de uma derivação dada a faixa do insumo.

**Abas correlatas já na planilha:** 1 (Percentuais), 2 (Inflação), 3 (Por habitante), 4 (Médias e
medianas), 10 (Margem de erro) e 20 (Taxas do PIB).

---

*Camada didática da rodada 3. Os casos com veículo nomeado e os veredictos ficam no relatório completo,
fora desta publicação.*

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
