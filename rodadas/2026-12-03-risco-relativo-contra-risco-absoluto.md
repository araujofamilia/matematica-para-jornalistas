# Risco relativo contra risco absoluto

**Rodada de 3 de dezembro de 2026.** Calculadora correspondente na planilha:
aba [**"19. Risco relativo e risco absoluto"**](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit?gid=189281478), em uso desde 11 de dezembro de 2026.

---

## O conceito em linguagem simples

**Risco absoluto** é a chance de algo acontecer com você, sobre o total de pessoas na sua situação.
É uma fração com o denominador à vista: 8 em cada 100, 5 em cada mil, 1 em cada 19.

**Risco relativo** é a comparação de dois riscos absolutos, um dividido pelo outro. Ele responde
"quantas vezes mais", não "quanto". E a divisão tem um efeito colateral que é a origem de quase todo
erro deste tema: **o denominador desaparece na conta**.

**Redução absoluta de risco** é a subtração em vez da divisão: a diferença entre os dois riscos, em
pontos percentuais.

**Número necessário para tratar** é 1 dividido pela redução absoluta. Diz quantas pessoas precisam
receber o tratamento para que uma delas se beneficie. É a medida que mais interessa a quem vai tomar
o remédio, e é a que quase nunca aparece na matéria.

### Por que isso derruba matéria

Fixe uma redução relativa de 25% e varie só o risco de base:

| Risco de base | Risco tratado | Redução absoluta | Pessoas a tratar para evitar 1 caso |
|---|---|---|---|
| 2% | 1,5% | 0,5 ponto | **200** |
| 20% | 15,0% | 5,0 pontos | **20** |
| 50% | 37,5% | 12,5 pontos | **8** |

"Reduz em 25%" é a mesma frase nas três linhas. Mas tratar 8 pessoas e tratar 200 pessoas são
políticas de saúde diferentes, orçamentos diferentes e decisões pessoais diferentes. **O percentual
relativo não distingue entre elas. Só o absoluto distingue.**

### O caso extremo, que vale decorar

Se um risco é de 1 em 1 milhão e **dobra**, ele passa a 2 em 1 milhão: um caso a mais por milhão de
pessoas. Se um risco é de 1 em 10 e dobra, ele passa a 2 em 10: cem mil casos a mais por milhão de
pessoas.

**A palavra "dobrou" é a mesma nos dois.** Daí a regra: "dobrou" sem risco de base não é informação,
é adjetivo com cara de número.

O exemplo histórico está na literatura. Em 1995, no Reino Unido, autoridades divulgaram que certas
pílulas anticoncepcionais de baixa dose **dobravam** o risco de trombose. A manchete correu o mundo.
Uma carta posterior na *Lancet* mostrou que o risco de base era tão pequeno que dobrar significava a
diferença entre **9.998 e 9.997 em cada 10 mil usuárias** permanecerem livres de trombose.

### As três medidas que não são a mesma coisa

**Risco relativo** divide dois riscos (eventos sobre o total).

**Razão de chances** divide duas chances (eventos sobre não eventos). Quando o desfecho é **raro**,
as duas quase coincidem. Quando o desfecho é **comum**, elas se separam muito, e chamar razão de
chances de "dobrou o risco" **superestima** o efeito:

| Risco de base | Razão de chances de 2,0 leva a | Risco relativo implícito |
|---|---|---|
| 1% | 2,0% | 1,98 |
| 10% | 18,2% | 1,82 |
| 30% | 46,2% | 1,54 |
| 45% | 62,1% | 1,38 |

**Razão de riscos instantâneos** é o que sai dos modelos de sobrevivência, como o de Cox. Compara a
**velocidade** com que os eventos aparecem ao longo do tempo, não a proporção final de pessoas
atingidas. A tradução honesta em matéria é "o evento apareceu mais rápido no grupo X", não "o risco
é tantas vezes maior".

---

## Conta-modelo, com dado de fonte pública primária

**Fonte:** ensaio clínico STAREE (atorvastatina em prevenção primária em idosos sem doença
cardiovascular conhecida), apresentado no congresso da Sociedade Europeia de Cardiologia em 29 de
agosto de 2026, com publicação simultânea no *New England Journal of Medicine*. Números conferidos
no comunicado oficial da Sociedade Europeia de Cardiologia:
`https://www.escardio.org/news/press/press-releases/cholesterol-lowering-medication-reduces-major-cardiovascular-events-by-30-per-cent-in-older-people-without-known-cardiovascular-disease/`

Dados do ensaio:

| Item | Valor |
|---|---|
| Randomizados | 9.971, na proporção de 1 para 1 |
| Intervenção | atorvastatina 40 mg por dia, contra placebo idêntico |
| Idade média | 74,7 anos; 52% mulheres |
| Seguimento mediano | 5,9 anos |
| Eventos do desfecho primário | 297 com atorvastatina, 412 com placebo |
| Taxa de eventos | 6,0% com atorvastatina, 8,3% com placebo |
| Razão de riscos | 0,70, intervalo de confiança de 95% de 0,61 a 0,82 |
| Sobrevida livre de incapacidade | 12,8% contra 13,6%, razão de riscos 0,94 (0,84 a 1,05), **sem diferença** |
| Eventos adversos graves | 2,7% nos dois grupos |

Os denominadores por braço não são publicados no comunicado. A divisão de 9.971 em 1 para 1 dá 4.985
e 4.986, e a inferência se confirma porque reproduz os percentuais publicados.

### A conta, passo a passo

```
Passo 1. Risco absoluto em cada grupo.
  grupo tratado : 297 / 4.985 = 0,05958 = 5,96%   (o comunicado publica 6,0%, confere)
  grupo placebo : 412 / 4.986 = 0,08263 = 8,26%   (o comunicado publica 8,3%, confere)

Passo 2. Risco relativo: divide um risco pelo outro.
  5,96 / 8,26 = 0,7210

Passo 3. Reducao RELATIVA de risco: 1 menos o risco relativo.
  1 - 0,7210 = 0,2790 = 27,9%
  (o estudo publica 30%, porque o modelo dele leva em conta o tempo de seguimento)

Passo 4. Reducao ABSOLUTA de risco: subtrai um risco do outro.
  8,26% - 5,96% = 2,31 pontos percentuais

Passo 5. Numero necessario para tratar: 1 dividido pela reducao absoluta.
  1 / 0,0231 = 43,4  ->  cerca de 43 pessoas tratadas por 5,9 anos
                         para evitar 1 evento cardiovascular grave

Passo 6. Em frequencia natural, que eh o formato melhor compreendido:
  de 83 eventos por mil pessoas  para  60 eventos por mil pessoas, em 5,9 anos

Passo 7. O que o intervalo de confianca significa em reducao relativa:
  razao de riscos de 0,82  ->  reducao de 18%
  razao de riscos de 0,61  ->  reducao de 39%
  ponto central 0,70       ->  reducao de 30%
```

### As duas lições da conta

**Primeira.** "Reduz o risco em 30%" e "de 83 em cada mil para 60 em cada mil, com 43 pessoas
tratadas para evitar um evento" descrevem **o mesmo fato**. Nenhum dos dois está errado. O que está
errado é publicar um sem o outro, porque só o segundo permite ao leitor de 70 anos decidir se vale a
pena tomar o remédio todos os dias pelos próximos seis anos.

**Segunda, sobre a palavra "até".** Escrever "reduz em **até** 30%" sugere que 30% é o teto do
benefício. O intervalo de confiança do estudo diz o contrário: a redução vai de 18% a 39%, com 30%
no **centro**. O qualificador "até" não protege o leitor, desinforma em outra direção.

---

## Segundo caso-modelo, com fonte brasileira

O rastreamento mamográfico é o exemplo mais limpo do tema em literatura nacional. Tesser e d'Ávila
(2016), nos *Cadernos de Saúde Pública*, publicam os dois números do mesmo fato:

```
Mortes por cancer de mama, por mil mulheres:
  sem rastreamento: 5 em mil = 0,5%
  com rastreamento: 4 em mil = 0,4%

Reducao RELATIVA : 1 - (4/5) = 20%
Reducao ABSOLUTA : 0,5% - 0,4% = 0,1 ponto percentual
Numero necessario: 1 / 0,001 = 1.000 mulheres rastreadas para evitar 1 morte

E o outro lado da conta, que a materia de rastreamento quase nunca traz:
  cerca de 10 mulheres sobrediagnosticadas e sobretratadas a cada 2.000 rastreadas
  por 10 anos, ou seja, 10 danos por 1 vida salva
```

"Reduz em 20% a mortalidade" e "reduz em 0,1 ponto percentual" são o mesmo número. A segunda frase
vem acompanhada da pergunta que a primeira esconde: e quantas mulheres são tratadas sem precisar?

---

## A régua de checagem, em quatro perguntas

Cabe num post-it ao lado do telefone.

1. **Por cento de quê?** Se a frase traz percentual de aumento ou de redução de risco, pergunte qual
   era o risco **antes**. Sem o risco de base, o percentual não tem tamanho.
2. **Qual é a medida?** Risco relativo, razão de chances e razão de riscos instantáneos são três
   coisas diferentes e só uma delas é risco. Pergunte à fonte qual ela usou, e desconfie quando o
   desfecho é comum.
3. **Quantos precisam para um?** Peça ou calcule o número necessário para tratar: 1 dividido pela
   diferença entre os dois riscos absolutos.
4. **Em cada quantos?** Traduza para frequência natural antes de publicar: "de 83 em mil para 60 em
   mil" em lugar de "30% menos". É o formato melhor compreendido, e não custa uma linha a mais.

---

## O que a pesquisa acadêmica mostra

### Sobre o uso pela imprensa

- **Oxman e colegas (2021)**, revisão sistemática de 44 estudos com metanálise: apenas **17%** das
  matérias sobre efeito de intervenção em saúde relatam o efeito **absoluto**, e 53% chegam a
  quantificar o efeito de alguma forma. *F1000Research*, DOI 10.12688/f1000research.52894.2.
- **Moynihan e colegas (2000)**, o estudo fundador: de 124 matérias que quantificaram o benefício de
  três remédios de prevenção, **103 deram só o benefício relativo**, 3 só o absoluto e **apenas 18
  deram os dois**. Metade citou especialista ou estudo com vínculo financeiro com o fabricante, e o
  vínculo foi revelado em só 39% desses casos. *New England Journal of Medicine*, DOI
  10.1056/nejm200006013422206.
- **Stryker e colegas (2009)**, análise de conteúdo de 5.327 matérias sobre câncer: quando há número,
  **apenas 26,2%** trazem o risco absoluto e o relativo juntos, e só 19% atingem o critério de
  comunicação ótima. *Preventing Chronic Disease*.
- **Freeman e colegas (2018)** explicam a causa, e não é má-fé: manchetes do tipo "dobra o risco"
  persistem porque os números absolutos "não estão disponíveis" no material de origem, ou porque
  jornalistas e assessores "não têm confiança para converter" o que receberam. *BMJ Evidence-Based
  Medicine*, DOI 10.1136/bmjebm-2018-111024.57.

### Sobre o efeito no leitor

- **Farmer, Freeman e colegas (2026)**, estudo de campo com mais de mil visitantes do site de
  notícias da BBC: o formato relativo produziu **erros individuais muito maiores** na estimativa do
  risco verdadeiro, e o formato absoluto **não reduziu** a compreensão declarada nem o interesse
  pela matéria. É a resposta pronta para quem disser que número absoluto espanta leitor. *Royal
  Society Open Science*, DOI 10.1098/rsos.261216.
- **Akl, Oxman e colegas (2011)**, revisão Cochrane de 35 estudos e 83 comparações: **frequência
  natural** é compreendida melhor que probabilidade ou percentual (diferença padronizada de 0,69,
  o maior efeito da revisão). E a parte incômoda: a redução **relativa** não é compreendida melhor
  nem pior que a absoluta, mas é **percebida como maior** (0,41) e é **mais persuasiva** (0,66).
  *Cochrane Database of Systematic Reviews*, DOI 10.1002/14651858.cd006776.pub2.
- **Nadanovsky e colegas (2024)**, ensaio randomizado brasileiro com 101 cirurgiões-dentistas: a
  maioria errou nos dois formatos, e **69% do grupo do risco relativo superestimaram o benefício,
  contra 45% do grupo dos números absolutos**, porque os dois grupos ignoraram a taxa de base. É a
  evidência nacional de que nem o especialista entende risco relativo sem taxa de base. *Brazilian
  Oral Research*, DOI 10.1590/1807-3107bor-2024.vol38.0070.

### Sobre a matemática, em português

- **Perez-Padilla, Patino e Ferreira (2019)**, *Jornal Brasileiro de Pneumologia*, DOI
  10.1590/1806-3713/e20190371. A única referência em revista brasileira que amarra risco relativo,
  redução absoluta e número necessário para tratar na mesma página, com a tabela que mostra o mesmo
  risco relativo produzindo números necessários para tratar completamente diferentes.
- **Duquia e Bastos (2007)**, *Scientia Medica*. Quatro páginas, o texto mais didático em português.
  Nomeia os três erros clássicos: tratar razão de chances como risco relativo, interpretar razão de
  chances como probabilidade, e ignorar o intervalo de confiança.
- **Merchán-Hamann, Tauil e Costa (2000)**, *Informe Epidemiológico do SUS*, DOI
  10.5123/S0104-16732000000400006. Arruma o vocabulário: risco relativo e razão de chances são
  **razões, não taxas**, e descrever resultado de razão de chances como "risco X% maior" é erro de
  interpretação.
- **Noordzij e colegas (2017)**, *Nephrology Dialysis Transplantation*, DOI 10.1093/ndt/gfw465. O
  título é o resumo do tema: um não pode ser interpretado sem o outro.
- **Tesser e d'Ávila (2016)**, *Cadernos de Saúde Pública*, DOI 10.1590/0102-311X00095914. O caso
  brasileiro do rastreamento mamográfico, com os 20% que são 0,1 ponto.

---

## A calculadora correspondente

Aba [**"19. Risco relativo e risco absoluto"**](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit?gid=189281478) da planilha "Matemática para
jornalistas", proposta nesta rodada e em uso desde 11 de dezembro de 2026.

Quatro entradas: eventos e total no grupo exposto ou tratado, eventos e total no grupo de comparação.

Cinco blocos de saída:
- **A)** as duas medidas lado a lado: risco absoluto em cada grupo (em percentual e em "N em cada
  mil"), risco relativo, variação relativa e diferença absoluta em pontos percentuais;
- **B)** número necessário para tratar, ou número necessário para causar dano, com o rótulo trocando
  sozinho conforme o sinal da diferença;
- **C)** razão de chances, a divergência dela em relação ao risco relativo, e um **aviso automático**
  quando o risco de base passa de 10%, avisando que chamar razão de chances de "dobro do risco"
  superestima o efeito;
- **D)** a **frase pronta de checagem**, que o repórter copia para o texto: "redução relativa de 28%,
  que corresponde a uma queda de 83 para 60 casos em cada mil pessoas, e exige tratar cerca de 43
  pessoas para evitar um caso";
- **E)** a **conta de volta**, para quando a matéria só publica o percentual relativo: entra o
  percentual e o risco de base, saem a diferença absoluta e o número necessário para tratar
  implícitos, mais uma tabela de sensibilidade do mesmo percentual aplicado a cinco bases
  diferentes.

**Como ler:** risco relativo responde "quantas vezes", risco absoluto responde "quanto". Os dois
descrevem o mesmo fato e nenhum dos dois está errado. O que está errado é publicar um sem o outro.
Quando a matéria só traz o relativo, use o bloco E para descobrir o que ela não disse.

---

*Projeto "Matemática para jornalistas", professor Artur Araújo, Jornalismo da PUC-Campinas. Todas as
contas deste texto foram refeitas em código. Os dados do ensaio STAREE foram conferidos no comunicado
oficial da Sociedade Europeia de Cardiologia em 3 de dezembro de 2026.*

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
