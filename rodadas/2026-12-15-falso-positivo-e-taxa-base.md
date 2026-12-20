# Falso positivo e taxa-base: deu positivo, e agora?

*Fórmula da semana de 15 de dezembro de 2026. Matemática para jornalistas, Prof. Artur Araújo, Jornalismo da
PUC-Campinas.*

Camada didática da calculadora 23. Aqui está o raciocínio, passo a passo e sem fórmula, a conta-modelo com
os números do estudo publicado, o que essa conta muda para quem pensa em fazer um exame, as referências e a
calculadora correspondente.

---

## 1. O conceito, em linguagem simples

Todo teste que "acusa" alguém pode errar de dois jeitos: deixar passar quem tem o problema ou acusar quem não
tem. Vale para exame de laboratório, teste rápido, bafômetro, reconhecimento facial e detector de texto feito
por IA.

Pense num alarme de fumaça na cozinha. Ele erra quando fica quieto num incêndio de verdade e quando apita
porque a torrada queimou. Cada número que o fabricante divulga mede um desses erros:

| Palavra | O que mede | No alarme de fumaça |
|---|---|---|
| **Sensibilidade** | a parte dos doentes que o teste pega | de cada 100 incêndios, em quantos ele apita |
| **Especificidade** | a parte dos sadios que o teste deixa em paz | de cada 100 torradas, em quantas ele fica quieto |
| **Valor preditivo positivo** | deu positivo, qual a chance de ser verdade | apitou, qual a chance de ser incêndio |

A pergunta de quem está com o resultado na mão é a terceira. E ela **não sai** da sensibilidade nem da
especificidade sozinhas: depende de um quarto número, a **taxa-base**, que é quantas pessoas do grupo testado
têm de fato o problema. Numa cozinha onde quase nunca há incêndio, quase todo apito é torrada.

### Por que um erro pequeno pesa tanto

Porque os sadios são muitos e os doentes são poucos. Um erro de 0,36% parece nada, mas é aplicado a quase
todo mundo. Um acerto de 39% parece pouco, e é aplicado a muito pouca gente. O resultado é que os alarmes
falsos ficam do mesmo tamanho que os verdadeiros.

### O jeito seguro de ler: trocar porcentagem por gente

Gerd Gigerenzer mostrou que médicos e pacientes erram muito quando a informação vem em porcentagens
condicionais ("99,6% de especificidade") e acertam muito mais quando ela vem em **frequências naturais**
("de 10 mil pessoas, tantas..."). A conta-modelo abaixo é feita assim.

---

## 2. Conta-modelo, com os números do estudo

**O caso.** O exame de sangue Galleri, da empresa norte-americana GRAIL, procura sinais de mais de 50 tipos de
câncer. Chegou ao Brasil em outubro de 2026, vendido pela Gênesis Genomics (Einstein e Fleury) por R$ 6.990,
com pedido médico ([Conselho Federal de Farmácia, 25/11/2026](https://site.cff.org.br/noticia/Noticias-gerais/25/11/2026/exame-de-sangue-que-busca-sinais-de-mais-de-50-tipos-de-cancer-chega-ao-brasil)).
A divulgação dá especificidade de 99,6% e sensibilidade de 39,3%.

**O estudo.** PATHFINDER 2, [Nature Medicine, 22/9/2026](https://doi.org/10.1038/s41591-026-04618-w): 32.007
adultos de 50 anos ou mais, sem sintomas, nos EUA e no Canadá; 287 positivos, 173 com câncer confirmado
([comunicado da Mayo Clinic](https://www.eurekalert.org/news-releases/1145047)).

### Passo 1. A conta de volta

| O que se quer | Conta | Resultado |
|---|---|---|
| Alarmes falsos | 287 menos 173 | 114 |
| Valor preditivo positivo | 173 dividido por 287 | 60,3% |
| Cânceres no ano | 173 dividido por 0,393 | cerca de 440 |
| Taxa-base | 440 dividido por 32.007 | 1,4% (uma pessoa em cada 73) |
| Cânceres sem alerta | 440 menos 173 | 267 |
| Especificidade refeita | 1 menos 114 dividido por (32.007 menos 440) | 99,64%, igual à publicada |

A última linha é a prova dos nove: com os números brutos do artigo, a especificidade publicada se refaz.

### Passo 2. As mesmas contas em 10 mil pessoas

1. Das 10 mil, 138 têm câncer naquele ano (1,4%) e 9.862 não têm.
2. Das 138 com câncer, o exame acende o alerta para 54 (39,3%). As outras 84 recebem negativo, mesmo doentes.
3. Das 9.862 sem câncer, o exame erra em 0,36%: 36 pessoas sadias recebem positivo.
4. Somando, 90 positivos. Desses, 54 têm câncer: **60 em 100**.

| 10 mil pessoas | Positivo | Negativo | Total |
|---|---|---|---|
| Tem câncer | 54 | 84 | 138 |
| Não tem câncer | 36 | 9.826 | 9.862 |
| Total | 90 | 9.910 | 10.000 |

Leia pela coluna do meio. O 99,64% fala da linha de baixo inteira; quem recebeu positivo está na coluna dos
90. Confundir as duas coisas é o erro mais comum, e aqui ele vale uns 40 pontos percentuais.

### Passo 3. O mesmo exame, outra população

| Quantos do grupo têm câncer | De cada 100 positivos, quantos são câncer |
|---|---|
| 1 em 1.000 (0,1%) | 10 |
| 1 em 200 (0,5%) | 35 |
| 1 em 100 (1%) | 52 |
| 1 em 73 (1,4%, o grupo do estudo) | 60 |
| 1 em 33 (3%) | 77 |
| 1 em 10 (10%) | 92 |

A pergunta de apuração, sempre: **testado em quem?**

---

## 3. O que a conta muda para a saúde de quem faz o exame

Esta seção não é conselho médico. É o que os números dizem, para o leitor levar à consulta.

**Rastreamento não é diagnóstico.** O Galleri é feito em quem não tem sintoma. Quem tem um sintoma (um
sangramento, um caroço, uma perda de peso sem explicação) precisa de consulta e de investigação dirigida a ele,
não de um teste de triagem.

**Depois de um positivo.** O exame não dá diagnóstico; o positivo tem de ser investigado com outros
procedimentos (CFF). O teste indica o provável órgão de origem do sinal: entre os positivos que eram câncer,
acertou em 91,3% das vezes, contando a primeira ou a segunda opção apontada (Mayo Clinic). Vêm exames de
imagem, às vezes biópsia, e dias ou semanas de espera. Para os 54 com câncer, isso pode antecipar o
diagnóstico. Para os 36 sem câncer, é o custo do alarme falso: exames que não seriam feitos, o risco que todo
procedimento invasivo tem e a angústia da espera.

**Depois de um negativo.** É o risco mais traiçoeiro, porque não assusta. Seis de cada dez cânceres do período
passaram sem alerta; nos tumores em estágio 1, os mais fáceis de tratar, a sensibilidade cai para 21,4% (CFF).
Negativo não é atestado de saúde.

**O exame não substitui o rastreamento de rotina.** Os próprios autores do estudo dizem que ele só pode
complementar o que já é recomendado. No SUS: mamografia a cada dois anos para mulheres de 50 a 69 anos
([Inca](https://www.inca.gov.br/sites/ufu.sti.inca.local/files//media/document//posicionamento_inca_rastreamento_do_cancer_de_mama.pdf));
desde maio de 2026, teste imunoquímico de sangue oculto nas fezes (FIT) para pessoas de 50 a 75 anos sem
sintomas ([Inca, 21/5/2026](https://www.gov.br/inca/pt-br/assuntos/noticias/2026/sus-adota-novo-exame-para-detectar-cancer-de-intestino-antes-dos-sintomas));
e teste molecular de DNA-HPV no rastreamento do colo do útero
([Agência Gov, fev/2026](https://agenciagov.ebc.com.br/noticias/202602/governo-do-brasil-amplia-o-cuidado-oncologico-no-pais)).

**O que ainda não se sabe.** O PATHFINDER 2 foi desenhado e financiado pela GRAIL, não teve grupo de
comparação e usou uma versão anterior do teste. O primeiro ensaio com sorteio de grupos, o NHS-Galleri (mais de
142 mil pessoas de 50 a 77 anos na Inglaterra), [publicou os resultados em setembro de 2026](https://www.qmul.ac.uk/news/latest-news/2026/medicine-and-dentistry/fmd/major-nhs-trial-provides-new-evidence-on-multi-cancer-blood-test.html):
não reduziu a soma de cânceres em estágio 3 e 4, que era o objetivo principal; houve menos estágio 4 no grupo
testado; cerca de metade dos positivos era câncer. Se isso vira menos mortes, só o acompanhamento mais longo
vai dizer.

**Perguntas para levar à consulta.**

1. Com a minha idade e o meu histórico, qual a chance de um positivo meu ser verdadeiro?
2. Se der positivo, que exames vêm depois, quanto custam e quanto tempo levam?
3. Se der negativo, o que continuo fazendo?
4. Estou com algum sintoma que mereça investigação direta, em vez de triagem?

### Para quem escreve sobre um teste

1. Pergunte "testado em quem?" antes de qualquer porcentagem.
2. Dê o resultado em pessoas: "de cada 100 positivos, 60 tinham câncer e 40 não".
3. Diga o que o teste deixa passar: "de cada 10 cânceres, 6 não foram detectados".
4. "Detecta mais de 50 tipos" é o que o teste procura, não quantos ele acha.
5. Diga quem pagou o estudo e se houve grupo de comparação.

---

## 4. Referências

- GIGERENZER, Gerd; EDWARDS, Adrian. Simple tools for understanding risks: from innumeracy to insight.
  *BMJ*, v. 327, p. 741-744, 2003. [Link](https://www.bmj.com/content/327/7417/741)
- GIGERENZER, Gerd et al. Helping doctors and patients make sense of health statistics. *Psychological
  Science in the Public Interest*, v. 8, n. 2, p. 53-96, 2007.
  [DOI 10.1111/j.1539-6053.2008.00033.x](https://doi.org/10.1111/j.1539-6053.2008.00033.x)
- PATHFINDER 2 (GRAIL e colaboradores). *Nature Medicine*, 22 set. 2026.
  [DOI 10.1038/s41591-026-04618-w](https://doi.org/10.1038/s41591-026-04618-w)
- Queen Mary University of London. Major NHS trial provides new evidence on multi-cancer blood test, 23 set.
  2026. [Link](https://www.qmul.ac.uk/news/latest-news/2026/medicine-and-dentistry/fmd/major-nhs-trial-provides-new-evidence-on-multi-cancer-blood-test.html)
- INSTITUTO NACIONAL DE CÂNCER (Inca). Posicionamento sobre faixa etária para rastreamento do câncer de mama.
  [Link](https://www.inca.gov.br/sites/ufu.sti.inca.local/files//media/document//posicionamento_inca_rastreamento_do_cancer_de_mama.pdf)

---

## 5. Calculadora correspondente

Aba **23. Falso positivo e taxa-base** da
[planilha Matemática para jornalistas](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit#gid=1469409164):
conta de volta do estudo (A), tabela de 2 por 2 para qualquer teste (B), o mesmo teste em outra taxa-base (C),
detector de IA numa turma (D) e frase pronta (E).

Caso comentado no blog: [Deu positivo. Qual a chance de ser câncer?](https://professorarturaraujo.com/?p=4735)
(publicação em 21 de dezembro de 2026). Sobre o bloco D:
[A norma que proíbe punir aluno só pelo detector de IA](https://professorarturaraujo.com/?p=4658)
(16 de dezembro de 2026).

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
