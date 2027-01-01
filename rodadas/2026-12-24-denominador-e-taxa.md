# Denominador e taxa: de quê, de quem, de quando

*Rodada de 24 de dezembro de 2026. Matemática para jornalistas, Prof. Artur Araújo, Jornalismo da
PUC-Campinas.*

Camada didática da calculadora 26. Aqui está o raciocínio, passo a passo, a conta-modelo com a mortalidade
materna em Cuba, outros quatro casos em que o número de baixo muda a notícia, o que não se sabe, as
referências e a calculadora correspondente.

---

## 1. O conceito, em linguagem simples

Taxa é uma divisão: **o que aconteceu, dividido pelo grupo em que podia acontecer**. Ela serve para comparar
lugares e anos de tamanhos diferentes. Trezentos casos numa cidade grande e trinta numa pequena não dizem nada
até cada um ser dividido pela sua população.

| Palavra | O que mede | Como se lê |
|---|---|---|
| **Numerador** | o que aconteceu: mortes, casos, reprovados | o número de cima da divisão |
| **Denominador** | o grupo em que aquilo podia acontecer: habitantes, nascidos vivos, inscritos | o número de baixo |
| **Base** | o tamanho do grupo de referência escolhido para a taxa ficar legível | "por 100 mil", "por mil", "por cento" |
| **Censo** | contagem das pessoas, casa a casa, a cada dez anos ou mais | um retrato de uma data |
| **Estimativa** | cálculo da população nos anos sem Censo | um retrato atualizado por conta |

### Uma analogia: a pizza

Saber que alguém comeu três fatias não diz nada até você saber em quantas a pizza foi cortada. Três de doze é
um quarto; três de quatro é quase tudo. O jornalista costuma conferir as fatias comidas e esquecer de
perguntar em quantas a pizza foi cortada.

### Três perguntas ao número de baixo

1. **De quê?** Qual é o grupo, e é nele que o fato pode acontecer?
2. **De quem?** Quem mediu: Censo, estimativa, cadastro, inscrição?
3. **De quando?** É do mesmo ano, e segue a mesma regra nas duas pontas da comparação?

E duas armadilhas. Com **poucos casos em cima**, um caso a mais mexe a taxa de forma visível. E **a taxa pode
subir só porque o grupo de baixo encolheu**.

---

## 2. A conta-modelo: uma morte a mais, 9% de alta

Entre 2024 e 2025, a mortalidade materna em Cuba passou de 40,6 para 44,1 por 100 mil nascidos vivos, e circulou
como alta de "quase 9%". O Ministério da Saúde Pública de Cuba (MINSAP) informou, na mesma nota em que divulgou
a taxa, que o aumento foi de uma morte.

### Passo 1: da taxa de volta às pessoas

| Ano | Nascidos vivos (dados definitivos) | Conta | Mortes maternas |
|---|---|---|---|
| 2024 | 71.358 | 40,6 x 71.358 ÷ 100.000 | 29 |
| 2025 | 68.064 | 44,1 x 68.064 ÷ 100.000 | 30 |

**Prova dos nove:** 29 ÷ 71.358 x 100.000 = 40,64 e 30 ÷ 68.064 x 100.000 = 44,08. As duas taxas publicadas
reaparecem.

### Passo 2: o tamanho da alta

| Com que números | Conta | Alta |
|---|---|---|
| Taxas arredondadas | 44,1 ÷ 40,6 | 8,6% |
| Números inteiros | 44,08 ÷ 40,64 | 8,5% |

### Passo 3: quem empurrou a taxa

Duas coisas mudaram juntas. Para saber o peso de cada uma, muda-se uma de cada vez.

| Se só isto tivesse mudado | Conta | A taxa subiria |
|---|---|---|
| As mortes | 30 ÷ 29 | 3,4% |
| Os nascimentos | 71.358 ÷ 68.064 | 4,8% |

As duas partes não se somam (3,4 e 4,8 dão 8,2, não 8,5), porque uma porcentagem incide sobre a outra, como nos
juros compostos. Para que somem o todo, usa-se o logaritmo, uma função que transforma multiplicação em soma. O
resultado: **42% da alta vem da morte a mais e 58% vem da queda dos nascimentos.**

### Passo 4: isso cabe no acaso?

Contagens pequenas balançam sozinhas. Uma contagem de 30 é compatível, com 95% de confiança, com um valor de
fundo entre 20 e 43 (intervalo de Poisson, a conta usada para eventos raros). Se a taxa de 2024 tivesse
continuado, seriam esperadas 27,7 mortes em 2025, bem dentro da faixa. Passar de 29 para 30 não mostra piora
nem melhora.

### Passo 5: o controle, na mesma nota

A mortalidade infantil cubana foi de 7,1 para 9,9 por mil nascidos vivos.

| Ano | Conta | Mortes de menores de um ano |
|---|---|---|
| 2024 | 7,1 x 71.358 ÷ 1.000 | cerca de 507 |
| 2025 | 9,9 x 68.064 ÷ 1.000 | cerca de 674 |

São umas 167 mortes a mais com menos bebês nascendo. Aqui o número de cima cresceu de verdade. Duas taxas da mesma
nota subiram por motivos diferentes, e só a conta mostra qual é qual.

---

## 3. Outros casos em que o número de baixo decide

### De quê e de quando: descobrir a população que alguém usou

O Brasil teve 1.571 vítimas de feminicídio em 2025, taxa de 1,4 por 100 mil mulheres, segundo o 20º Anuário
Brasileiro de Segurança Pública. Por qual população dividiram? Faz-se a conta de trás para a frente:
1.571 ÷ 1,4 x 100.000 = 112 milhões. Como "1,4" pode ser qualquer valor de 1,35 a 1,45, a população fica entre
108 e 116 milhões.

| População candidata | Tamanho | Taxa que daria | Bate com 1,4? |
|---|---|---|---|
| Total do país, estimativa 2025 | 213.400.000 | 0,7 | não |
| Mulheres, Censo 2022 | 104.548.325 | 1,5 | não |
| Mulheres em 2025 (51,5% da estimativa, aproximação) | 109.901.000 | 1,4 | sim |

Os casos são os mesmos nas três linhas. Trocar mulheres por habitantes corta a taxa quase pela metade; trocar a
estimativa pelo Censo muda a casa decimal. O Anuário está certo: usou o grupo em risco, com população atualizada.

### O grupo mudou de regra: o Enamed

No exame dos formandos de Medicina, 7.130 dos 26.801 avaliados em 2026 (26,6%) ficaram abaixo da proficiência,
contra 12.827 dos 39.258 inscritos em 2025 (32,7%). Mas em 2025 entravam alunos do 11º semestre, e em 2026 só os do 12º.

| Passo | Conta | Resultado |
|---|---|---|
| Não proficientes em 2025 | 39.258 inscritos menos 26.431 proficientes | 12.827 |
| Percentual de 2025 | 12.827 ÷ 39.258 | 32,7% |
| Queda em pessoas | 7.130 ÷ 12.827 | cerca de 44% a menos |
| Queda do grupo avaliado | 26.801 ÷ 39.258 | cerca de 32% a menos |
| Parte da queda em pessoas explicada só pelo grupo menor | (39.258 menos 26.801) x 0,327 ÷ 5.697 | cerca de 71% |

O percentual melhorou uns 6 pontos. Pode ser curso melhor, pode ser turma mais perto do diploma, podem ser as duas
coisas: com o que foi publicado não dá para separar. Falta o resultado de 2025 só do 12º semestre.

*Correção de 1º de janeiro de 2027: a versão anterior usava "cerca de 33%" de 39.005, a base que a imprensa publicou em
dezembro de 2026. Uma apresentação do Inep traz 39.258 inscritos junto com o número exato de proficientes, e as contas
foram refeitas com ela. A conclusão é a mesma.*

### Meta em taxa traduzida em gente: o Plano Nacional de Educação

A Lei 15.388, de 14 de abril de 2026, quer chegar, no fim da vigência do plano, a 60 mestres titulados por ano a
cada 100 mil habitantes. Em 2025 foram 63,5 mil mestres para 213,4 milhões de habitantes.

| Passo | Conta | Resultado |
|---|---|---|
| Taxa de 2025 | 63.500 ÷ 213.400.000 x 100.000 | 29,8 por 100 mil |
| Meta em gente, com a população de 2025 | 60 x 213.400.000 ÷ 100.000 | 128 mil por ano |
| Meta em gente, com 219 milhões (hipótese) | 60 x 219.000.000 ÷ 100.000 | 131 mil por ano |

"60 por 100 mil" parece ajuste técnico; em gente, é dobrar. A taxa é a forma certa de fixar a meta, porque
acompanha a população. O leitor precisa das duas.

### Censo numa ponta, estimativa na outra

O Censo 2022 contou 203,1 milhões de pessoas; a estimativa de 2025 é de 213,4 milhões. Parece crescimento de 5,1%
em três anos. Mas o próprio IBGE projeta que em 2022 o país já tinha 210,9 milhões, 3,9% acima do que o
recenseamento contou. Boa parte dos 5,1% é troca de régua, não gente nova. Quem calcula "por habitante" com o Censo
em 2022 e a estimativa em 2025 põe essa diferença dentro do resultado.

---

## 4. O que o número muda para quem lê

- **Para quem lê a notícia:** "subiu 9%" pede duas perguntas: quantos casos a mais, e o grupo ficou do mesmo
tamanho? Se a resposta for "um" e "não, encolheu", a notícia é outra.
- **Para quem cobre saúde:** a queda dos nascimentos em Cuba (90.449 em 2023, 71.358 em 2024, 68.064 em 2025) é
notícia por si, e estava escondida no denominador.
- **Para quem cobra o poder público:** toda taxa oficial deve vir com população, ano e fonte. Sem isso, duas taxas
do mesmo órgão podem não ser comparáveis.

## 5. O que se sabe e o que não se sabe

| Sabe-se | Não se sabe |
|---|---|
| As taxas de 40,6 e 44,1, mantidas nos anuários definitivos do MINSAP | se o registro de mortes está completo: todos os números saem do próprio governo cubano |
| Que a diferença foi de uma morte, segundo o MINSAP | o número de mortes de 2024 publicado como tal: aqui, as 29 foram deduzidas da taxa (as 30 de 2025 constam do anuário, segundo a revista Alas Tensas) |
| Que 29 e 30 reproduzem as taxas publicadas | de onde saiu a taxa de 44,8 para 2024 que aparece numa frase de um documento da OPAS, cuja tabela traz 40,6 |
| Que a mortalidade infantil cresceu em casos | quanto do resultado do Enamed é melhora e quanto é mudança de regra |

**Preliminar contra definitivo.** Os primeiros totais do MINSAP foram 71.374 nascimentos em 2024 e 68.051 em 2025, e a nota de janeiro de 2026 falou em
3.108 a menos, quando a diferença entre os dois totais era de 3.323. Os definitivos são 71.358 e 68.064, 3.294 a menos. Com uns ou
com outros, a alta é de 8,5% e 58% dela vem dos nascimentos.

**Uma frase que viraria a manchete.** Ficamos com 40,6 porque é o número do anuário definitivo, do escritório de estatística cubano e
da tabela da OPAS. Se valesse o outro, 44,8 por 100 mil seriam 32 mortes em 2024, e a taxa de 2025 teria **caído**. Com
números pequenos, três registros decidem se o ano foi de alta ou de queda.

**O que não concluir:** que a saúde materna em Cuba vai bem, nem que piorou por causa desse número. A conta diz só
que essa variação, sozinha, não sustenta nenhuma das duas frases.

---

## 6. Para quem escreve

**Frases certas**

- "A taxa passou de 40,6 para 44,1 por 100 mil nascidos vivos, o que corresponde a uma morte a mais (de 29 para
30), num ano em que nasceram 4,6% menos bebês."
- "O percentual de formandos abaixo da proficiência caiu de 32,7% para 26,6%, mas a regra de quem entra na
conta mudou."
- "O plano quer 60 mestres por 100 mil habitantes, o que significa dobrar o número de titulados por ano."

**Armadilhas**

- Escrever "por 100 mil" sem dizer por 100 mil o quê.
- Escrever "por 100 mil partos" quando a conta é por nascidos vivos (gêmeos e natimortos separam os dois).
- Chamar de tendência a variação de um ano com menos de 100 casos.
- Comparar taxa calculada com o Censo com taxa calculada com estimativa.
- Fazer ranking de cidades pequenas pela taxa: com denominador pequeno, elas ocupam o topo e o fim da lista por
acaso.

**Perguntas para a fonte**

1. Qual população foi usada, de que ano e de que órgão?
2. Quantos casos há em números absolutos, nos dois anos?
3. A regra de quem entra no grupo mudou?
4. Os dados são preliminares ou definitivos?

### Para a sala de aula

1. **A taxa sem dono.** A turma recebe "1.571 casos, 1,4 por 100 mil" e descobre qual população foi usada.
2. **Uma morte, nove por cento.** Em duplas, refazer a conta com 29, 30, 71.358 e 68.064 e escrever duas
manchetes: uma com a taxa, outra com o que aconteceu. Qual informa mais?
3. **O grupo mudou.** Com os números do Enamed, decidir se dá para escrever "a formação médica melhorou" e o que
seria preciso pedir ao Inep.
4. **Fechamento.** Cada aluno escreve a regra do denominador numa frase.

---

## 7. O que diz a pesquisa

Os trabalhos abaixo foram consultados pelo resumo ou pela ficha, não na íntegra: confira o texto antes de citar.

- A tendência de olhar o número de cima e esquecer o de baixo tem nome: **negligência do denominador** (Reyna e
Brainerd, 2008).
- O formato muda o julgamento: num experimento com dados oficiais, números absolutos levaram a avaliação pior do
governo que taxas (James e Van Ryzin, 2019). Por isso, publique os dois.
- Lugares pequenos ocupam os dois extremos de qualquer ranking de taxas (Wainer, 2007). No Brasil, o mesmo
problema foi tratado com a mortalidade infantil dos municípios mineiros (Assunção e colegas, 1998).
- A desinformação com números raramente inventa o dado: omite denominador, período, definição ou base de comparação
(Erokhin e Komendantova, 2026).

## 8. Referências

**Dados**

- MINSAP. [2025 en Cuba: un año de intensos desafíos para la salud materno-infantil](https://salud.msp.gob.cu/2025-en-cuba-un-ano-de-intensos-desafios-para-la-salud-materno-infantil), janeiro de 2026.
- Cubadebate. [Cuba cerró el 2024 con una tasa de mortalidad infantil de 7.1](http://www.cubadebate.cu/especiales/2025/01/03/cuba-cerro-el-2024-con-una-tasa-de-mortalidad-infantil-de-7-1-por-cada-mil-nacidos-vivos/), 3/1/2025 (dados preliminares: 71.374 nascidos vivos).
- MINSAP. [Anuario Estadístico de Salud 2024](https://files.sld.cu/dne/files/2025/09/AES-2024-para-sitio-3.pdf) (taxa de 40,6) e [Indicadores básicos 2024](https://files.sld.cu/dne/files/2025/11/Indicad-B%C3%A1s-2024.pdf) (71.358 nascidos vivos), 2025; consultados por trechos.
- MINSAP. [Anuario Estadístico de Salud 2025](https://files.sld.cu/dne/files/2026/10/AES-18-10-26.-Versi%C3%B3n-electr%C3%B3nica.pdf), outubro de 2026 (taxa de 44,1); consultado por trechos.
- Alas Tensas. [El desafío de parir en Cuba](https://alastensas.com/observatorio/el-desafio-de-parir-en-cuba-las-mujeres-detras-de-la-crisis-demografica/), dezembro de 2026 (30 mortes maternas e 68.064 nascimentos em 2025).
- Cubanet. [Cuba: aumenta tasa de mortalidad materna y disminuyen nacimientos](https://www.cubanet.org/cuba-aumenta-tasa-de-mortalidad-materna-y-disminuyen-nacimientos/), janeiro de 2025 (90.449 nascimentos em 2023).
- Organização Pan-Americana da Saúde. [Documento sobre a situação de saúde em Cuba](https://www.paho.org/sites/default/files/2026/04/phsa-cuba-es-revised-033126.pdf), revisão de 31/3/2026.
- Diario de Cuba. [Embarazos de riesgo, cesáreas tardías y muertes](https://diariodecuba.com/cuba/1792512070_69412.html), 2026 (a alta de 8,6%).
- Agência Brasil. [Mortes violentas caem 8,2% no país em 2025; feminicídios aumentam 4%](https://agenciabrasil.ebc.com.br/direitos-humanos/noticia/2026-07/mortes-violentas-caem-82-no-pais-em-2025-feminicidios-aumentam-4), 23/7/2026.
- Fórum Brasileiro de Segurança Pública. [Anuário Brasileiro de Segurança Pública 2026](https://forumseguranca.org.br/wp-content/uploads/2026/07/anuario-2026.pdf).
- IBGE Educa. [Quantidade de homens e mulheres](https://educa.ibge.gov.br/jovens/conheca-o-brasil/populacao/18320-quantidade-de-) (Censo 2022) e [População estimada passa de 213 milhões](https://educa.ibge.gov.br/jovens/materias-especiais/23077-populacao-estimada-passa-213-milhoes.html) (2025).
- A Gazeta (Folhapress). [Brasil tem 212,6 milhões de habitantes, diz IBGE](https://www.agazeta.com.br/brasil/brasil-tem-2126-milhoes-de-habitantes-diz-ibge-0824), agosto de 2024 (210,9 milhões projetados para 2022).
- Gazeta do Povo. [Um em cada quatro formandos em medicina fica abaixo do nível esperado no Enamed](https://www.gazetadopovo.com.br/republica/um-em-cada-quatro-formandos-em-medicina-fica-abaixo-do-nivel-esperado-no-enamed/), dezembro de 2026.
- Agência Gov. [Enamed: divulgadas avaliação dos cursos de Medicina e medidas de supervisão](https://agenciagov.ebc.com.br/noticias/202601/enamed-divulgadas-avaliacao-dos-cursos-de-medicina-e-medidas-de-supervisao), janeiro de 2026 (67% de proficientes em 2025).
- Inep. [Apresentação sobre o Enamed 2025](https://abmes.org.br/arquivos/documentos/Inep_SIGIES_ABRAFI_2026-site-abmes.pdf), 2026 (39.258 inscritos e 26.431 proficientes, tabela por categoria administrativa).
- [Lei 15.388, de 14 de abril de 2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/l15388.htm) (Plano Nacional de Educação).
- Agência Brasil. [Pós-graduação brasileira quase triplica em pouco mais de duas décadas](https://agenciabrasil.ebc.com.br/educacao/noticia/2026-12/pos-graduacao-brasileira-quase-triplica-em-pouco-mais-de-duas-decadas), dezembro de 2026.

**Pesquisa**

- Reyna, V. F.; Brainerd, C. J. Numeracy, ratio bias, and denominator neglect in judgments of risk and probability. *Learning and Individual Differences*, 18(1), 89-107, 2008. [DOI](https://doi.org/10.1016/j.lindif.2007.03.011)
- James, O.; Van Ryzin, G. G. Rates and the judgment of government performance. *Journal of Behavioral Public Administration*, 2(2), 2019. [DOI](https://doi.org/10.30636/jbpa.22.41)
- Yun, J. Frequency or total number? *Judgment and Decision Making*, 17(1), 215-236, 2022. [DOI](https://doi.org/10.1017/s1930297500009086)
- Wainer, H. The Most Dangerous Equation. *American Scientist*, 95(3), 249-256, 2007.
- Erokhin, D. V.; Komendantova, N. When numbers mislead: Data interpretation in fact-checked misinformation. *Statistical Journal of the IAOS*, 42(4), 904-915, 2026. [DOI](https://doi.org/10.1177/18747655261480959)
- Assunção, R. M.; Barreto, S. M.; Guerra, H. L.; Sakurai, E. Mapas de taxas epidemiológicas: uma abordagem Bayesiana. *Cadernos de Saúde Pública*, 14(4), 713-723, 1998. [DOI](https://doi.org/10.1590/S0102-311X1998000400013)
- Magrini, M. A. de O. Violência e insegurança nas cidades brasileiras. *Brazilian Geographical Journal*, 9(1), 89-105, 2018. [Página](https://seer.ufu.br/index.php/braziliangeojournal/article/view/50853)
- Gehlen, M. A. Jornalismo de (im)precisão: o conhecimento matemático e a apuração de números. Tese de doutorado, PUCRS, 2016. [Página](https://tede2.pucrs.br/tede2/handle/tede/7001)

---

## 9. A calculadora

Aba **26. Denominador e taxa** da planilha
[Matemática para jornalistas](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit#gid=260026),
em sete blocos: (A) que população o órgão usou, a conta de volta; (B) mesma contagem, outro grupo embaixo; (C) a
taxa mudou: foram os casos ou foi o grupo; (D) o grupo mudou entre os anos; (E) meta em taxa traduzida em gente;
(F) por habitante entre Censo e estimativa; (G) frase pronta. Células amarelas são entrada, verdes são resultado.
Conversa com as abas 3 (Por habitante) e 13 (Letalidade e mortalidade).

Caso comentado no blog: [Uma morte a mais, 9% de alta](https://professorarturaraujo.com/?p=4861)
(publicação em 12 de janeiro de 2027).

---

*Aviso: este texto foi produzido com o auxílio de inteligência artificial. A revisão e a checagem dos fatos e
dos links são do autor.*

*Autoria: Artur Vasconcellos Araujo. [Currículo Lattes](http://lattes.cnpq.br/9595280289906682) ·
ORCID [0009-0000-2811-7380](https://orcid.org/0009-0000-2811-7380).*
