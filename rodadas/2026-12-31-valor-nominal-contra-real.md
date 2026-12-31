# Valor nominal contra valor real: dividir, não subtrair

*Rodada de 31 de dezembro de 2026. Matemática para jornalistas, Prof. Artur Araújo, Jornalismo da
PUC-Campinas.*

Camada didática das calculadoras 2 e 28. Aqui estão o conceito, a conta passo a passo com a inflação oficial, a escolha
da janela e do índice, o que o arredondamento permite afirmar, as referências e as calculadoras correspondentes.

---

## 1. O conceito, em linguagem simples

**Valor nominal** é o número de reais que aparece no papel na data. **Valor real** é esse número depois de
descontado o quanto os preços subiram: é o poder de compra. Se um salário sobe 5% e os preços também sobem 5%, o
ganho real é zero.

| Palavra | O que mede | Como se lê |
|---|---|---|
| **Nominal** | a quantia em reais de cada data | "em valores da época", "em reais correntes" |
| **Real** | o poder de compra | "descontada a inflação" |
| **Deflacionar** | tirar a inflação de um valor | trazer tudo para os preços de uma mesma data |
| **Deflator** | a inflação escolhida para fazer o desconto | sempre com nome: IPCA, INPC, IGP-DI |

### Uma analogia: o carrinho de compras

O valor nominal conta as notas na carteira. O valor real conta o que cabe no carrinho. Se a carteira engordou e o
carrinho voltou para casa igual, não houve ganho.

### Três perguntas antes de escrever "real"

1. **Qual índice?** IPCA (inflação oficial, famílias com renda de 1 a 40 salários mínimos), INPC (famílias de 1 a
   5 salários mínimos, usado em salários e benefícios), IGP-M e IGP-DI (pesam os preços no atacado e reagem forte
   ao dólar), deflator do PIB (preços de tudo o que se produz).
2. **Que janela?** "No ano" (de janeiro até o mês), "em 12 meses" e "mesmo período do ano anterior" são inflações
   diferentes.
3. **Recorde em quê?** Um orçamento que só repõe a inflação bate recorde nominal todo ano. Para valer como recorde
   de poder de compra, a série tem de estar deflacionada.

---

## 2. A conta certa: dividir

**Variação real = (1 + variação nominal) ÷ (1 + inflação), menos 1.** É a chamada equação de Fisher.

Subtrair a inflação da variação nominal é um atalho. Com números pequenos ele chega perto; com números grandes,
erra feio:

| Nominal | Inflação | Pela subtração (atalho) | Pela divisão (certa) |
|---|---|---|---|
| 3,3% | 5,2% | -1,9% | -1,8% |
| 10% | 5% | 5,0% | 4,8% |
| 50% | 40% | 10,0% | 7,1% |
| 100% | 80% | 20,0% | 11,1% |

Por que não se subtrai? Porque a inflação encarece tudo, inclusive o pedaço que você ganhou a mais. Quem tinha
R$ 100 e passou a ter R$ 200, com preços 80% maiores, compra o que antes custava 200 ÷ 1,80 = R$ 111,11. O ganho é
de 11,1%, e não de 20%.

---

## 3. A conta-modelo: quase dobrou ou só voltou ao que era?

**Pergunta:** um benefício ficou congelado em R$ 5.500 desde janeiro de 2015 e vai para R$ 10.500. É aumento real
ou reposição?

Fonte da inflação: IPCA mensal, [série 433 do Banco Central](https://api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados?formato=json&dataInicial=01/01/2015&dataFinal=30/11/2026)
(consulta de 31 de dezembro de 2026).

| Passo | Conta | Resultado |
|---|---|---|
| 1. Acumular a inflação, multiplicando mês a mês, de janeiro de 2015 a novembro de 2026 | 1,0124 × 1,0122 × ... × 1,0036 | 1,9051, ou **90,5%** |
| 2. Corrigir o valor antigo | 5.500 × 1,9051 | **R$ 10.478** |
| 3. Variação nominal | 10.500 ÷ 5.500, menos 1 | 90,9% |
| 4. Variação real | 1,9091 ÷ 1,9051, menos 1 | **0,2%** |
| 5. Prova dos nove | 1,9051 × 1,0021 × 5.500 | R$ 10.500 |

O "quase dobrou" é nominal. Em poder de compra, o benefício voltou ao que valia em 2015. Isso não diz se ele é justo
nem se deveria existir: diz só o tamanho do aumento.

---

## 4. A janela muda o resultado

Uma venda cresceu 4,4% em novembro de 2026 contra novembro de 2025. Que inflação descontar?

| Janela | Inflação (IPCA) | Variação real |
|---|---|---|
| No ano (janeiro a novembro de 2026) | 4,47% | -0,07% |
| Em 12 meses (dezembro de 2025 a novembro de 2026) | 4,82% | **-0,4%** |

A certa é a de 12 meses. A do ano deixa de fora dezembro de 2025, que também encareceu os preços entre um novembro e
outro. Regra prática: **a inflação tem de cobrir o mesmo intervalo da comparação**.

---

## 5. O índice pode mudar até a direção

Entre a média de 1998 e a média de 2000, o INPC subiu 11,3% e o IGP-DI, 26,5% (contas sobre as séries
[188](https://api.bcb.gov.br/dados/serie/bcdata.sgs.188/dados?formato=json&dataInicial=01/01/1998&dataFinal=31/12/2000) e
[190](https://api.bcb.gov.br/dados/serie/bcdata.sgs.190/dados?formato=json&dataInicial=01/01/1998&dataFinal=31/12/2000)
do Banco Central). No meio houve a desvalorização do real, em janeiro de 1999, que pesou mais no atacado.

Imagine uma despesa que subiu 20% em reais nesse período (número inventado, só para a conta):

| Deflator | Conta | Variação real |
|---|---|---|
| INPC | 1,20 ÷ 1,1134 | **+7,8%** |
| IGP-DI | 1,20 ÷ 1,2653 | **-5,2%** |

A mesma despesa "cresceu" ou "encolheu", conforme o índice. Por isso o nome do índice vai na matéria, com o motivo
da escolha.

---

## 6. Antes de acusar o erro, teste o arredondamento

Uma fonte diz: alta nominal de 3,3%, inflação de 5,2%, queda real de 1,9%. A divisão dá 1,8%. A fonte subtraiu?

Não dá para afirmar. Os números publicados já vêm arredondados: 3,3% pode ser qualquer valor entre 3,25% e 3,35%, e
5,2%, entre 5,15% e 5,25%. Com essas pontas, a divisão certa vai de -1,7% a -1,9%. O número publicado cabe na
faixa.

Outra fonte diz: queda nominal de 2,3%, inflação de 5,2%, queda real de 7,5%. A divisão vai de -7,2% a -7,0%.
Aqui 7,5% fica fora da faixa, e coincide com a soma 2,3 + 5,2. O indício de subtração é forte; quem fez a conta, só
perguntando à fonte.

---

## 7. O que a conta não diz

- **Não diz quem ganhou.** A inflação oficial é uma média; quem gasta mais com comida ou aluguel sente outra.
- **Não diz se a previsão vai se cumprir.** Descontar inflação projetada de venda projetada é previsão sobre previsão.
- **Não diz o motivo.** Queda real mostra o tamanho, não a causa.

---

## 8. Para quem escreve

- Ponha o índice e a janela junto do número: "descontado o IPCA de 12 meses até novembro".
- Divida, não subtraia.
- Desconfie de "recorde" em valores da época.
- Não compare crescimento nominal de um setor com crescimento do PIB, que já sai sem a inflação: deflacione o setor
  primeiro.
- Leve o número real para a frase principal. Uma replicação com 604 pessoas indica que informar a inflação não basta
  para desfazer a ilusão do valor nominal (Ziano e colegas, 2020).

---

## 9. Referências

Metadados conferidos; os textos não foram lidos na íntegra para esta rodada, com exceção da tabela da nota de Schwarzer.

- Shafir, E.; Diamond, P.; Tversky, A. Money Illusion. *The Quarterly Journal of Economics*, 112(2), 341-374, 1997. [DOI](https://doi.org/10.1162/003355397555208)
- Ziano, I. et al. Revisiting "money illusion": Replication and extension of Shafir, Diamond, and Tversky (1997). *Journal of Economic Psychology*, 83, 102349, 2020. [DOI](https://doi.org/10.1016/j.joep.2020.102349)
- Darriet, E.; Guille, M.; Vergnaud, J.-C.; Shimizu, M. Money illusion, financial literacy and numeracy: Experimental evidence. *Journal of Economic Psychology*, 76, 102211, 2019. [DOI](https://doi.org/10.1016/j.joep.2019.102211)
- Ferreira, M. M. et al. Replication: The money illusion effect in a Brazilian sample and meta-analyses. *Journal of Economic Psychology*, 104, 102744, 2024. [DOI](https://doi.org/10.1016/j.joep.2024.102744)
- Maier, S. R. Numbers in the News: a mathematics audit of a daily newspaper. *Journalism Studies*, 3(4), 507-519, 2002. [DOI](https://doi.org/10.1080/1461670022000019191)
- Schwarzer, H. Nota sobre efeitos da opção entre diversos índices para deflacionamento de valores nominais. *Políticas Sociais: acompanhamento e análise*, Ipea, n. 3, p. 128-130, ano a confirmar. [Página](https://repositorio.ipea.gov.br/bitstream/11058/4772/1/bps_n.3_ensaio3_nota.pdf). Vale pela discussão sobre a escolha do índice; os valores da tabela não foram usados aqui, porque a coluna do INPC não bateu com a série oficial quando a conta foi refeita.
- Campos, C. R.; Coutinho, C. Q. S. O juro real no contexto da educação financeira crítica. *Tangram: Revista de Educação Matemática*, 2(2), 67-86, 2019. [DOI](https://doi.org/10.30612/tangram.v2i2.8863)
- Gehlen, M. A. Jornalismo de (im)precisão: o conhecimento matemático e a apuração de números. Tese de doutorado, PUCRS, 2016. [Página](https://tede2.pucrs.br/tede2/handle/tede/7001)

---

## 10. As calculadoras

Aba **2. Inflação** da planilha [Matemática para jornalistas](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit#gid=245258842): crescimento real pela divisão, correção de valor
antigo e inflação acumulada a partir das taxas mensais.

Aba **28. Real ou nominal**, na [mesma planilha](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit#gid=951020860), em seis blocos: (A) o real publicado fecha, com a folga do
arredondamento; (B) que janela de inflação usar; (C) o índice muda a manchete; (D) o recorde é nominal ou real; (E)
setor contra PIB; (F) frase pronta. Células amarelas são entrada, verdes são resultado.

Caso comentado no blog: [O mínimo subiu 7,5% ou 2,5%?](https://professorarturaraujo.com/?p=5006)
(publicação em 19 de janeiro de 2027).

---

*Aviso: este texto foi produzido com o auxílio de inteligência artificial. A revisão e a checagem dos fatos e
dos links são do autor.*

*Autoria: Artur Vasconcellos Araujo. [Currículo Lattes](http://lattes.cnpq.br/9595280289906682) ·
ORCID [0009-0000-2811-7380](https://orcid.org/0009-0000-2811-7380).*
