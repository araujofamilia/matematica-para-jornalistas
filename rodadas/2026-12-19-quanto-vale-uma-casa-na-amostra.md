# Quanto vale uma casa na amostra: peso amostral e recorte pequeno

*Rodada de 19 de dezembro de 2026. Matemática para jornalistas, Prof. Artur Araújo, Jornalismo da
PUC-Campinas.*

Camada didática da calculadora 24. Aqui está o raciocínio, passo a passo, a conta-modelo com um arquivo que o
IBGE publicou em novembro de 2026, o que ela muda para quem escreve com números de pesquisa, as referências e
a calculadora correspondente.

---

## 1. O conceito, em linguagem simples

Pesquisa por amostra ouve uma parte e fala pelo todo. Cada resposta, então, "representa" outras pessoas ou
casas que não foram ouvidas. Duas perguntas resolvem quase tudo:

| Pergunta | Conta | O que diz |
|---|---|---|
| **Quanto pesa cada resposta?** | universo dividido pela amostra | de quantas casas cada resposta fala |
| **Quanto vale cada resposta no resultado?** | 100 dividido pela amostra | quantos pontos percentuais uma resposta a mais ou a menos move |

A primeira é o **peso amostral**. A segunda é a que interessa a quem escreve: com 1.000 respostas, cada uma
vale 0,1 ponto; com 20, cada uma vale 5 pontos. O problema nunca é a fração sorteada, é o número absoluto de
respostas **dentro do recorte** que a matéria quer mostrar.

### O Censo tem dois questionários

O básico, que todos os domicílios respondem (quem mora, idade, sexo, cor ou raça, alfabetização), sai até o
setor censitário, um pedaço de bairro com algumas centenas de domicílios. O da amostra, mais longo
(rendimento de todos os moradores, deslocamento, deficiência, migração), vai só para uma parte sorteada das
casas e sai só em recortes maiores, as áreas de ponderação. A calculadora mostra por quê.

---

## 2. A conta-modelo

Em 26 de novembro de 2026, o IBGE publicou no FTP do Censo 2022, sem anúncio, o arquivo
`Numero_domicilios_particulares_permanentes_ocupados_amostra_setor_censitario` (pasta
[Agregados_por_Setores_Censitarios_Outros](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios_Outros/)),
com três colunas: o código do setor, quantos domicílios ocupados responderam à amostra e quantos o setor tem.
Conferido em 19 de dezembro de 2026, para Campinas:

| Recorte | Respostas | Domicílios ocupados | Fração | Peso | Margem, pior caso |
|---|---|---|---|---|---|
| Campinas inteira (2.520 setores) | 50.490 | 1.134.878 | 4,4% | 22,5 | 0,4 ponto |
| Setor típico do distrito-sede (350950205000452) | 19 | 447 | 4,3% | 23,5 | 22,0 pontos |

A fração é quase a mesma; a margem, cinquenta vezes maior. No setor:

1. Cada resposta vale 100 / 19 = **5,3 pontos percentuais**. Uma família a mais ou a menos leva um resultado
   de 30% para 25% ou 35%.
2. Margem de erro com 95% de confiança, com correção para população pequena:
   1,96 × raiz(0,3 × 0,7 / 19) × raiz((447 − 19) / (447 − 1)) = **20,2 pontos**. O "30%" do setor pode ser
   qualquer coisa entre 10% e 50%.
3. Para margem de 5 pontos, o setor precisaria de 208 respostas: quase metade dos domicílios e 11 vezes o que
   a amostra ouviu.
4. Juntando setores típicos (19 respostas cada), uma margem de 3 pontos pede 1.068 respostas, ou 57 setores,
   cerca de 25 mil domicílios: uma região da cidade, não um bairro.

Na distribuição de Campinas, metade dos setores tem 19 respostas ou menos; 425 têm menos de 10; 155 têm menos
de 5; 45 não têm nenhuma.

**Ressalva de método.** A margem supõe sorteio simples. O desenho real da amostra do Censo é mais complexo, e
a margem verdadeira pode ser um pouco diferente; a ordem de grandeza é essa.

---

## 3. O que isso muda para quem escreve

1. Dado do questionário básico pode descer ao setor; dado da amostra, não. Descubra de qual questionário saiu
   o número antes de usá-lo.
2. Antes de publicar um percentual de recorte pequeno, pergunte quantas respostas estão atrás dele. 100
   dividido por esse número diz quanto cada uma vale.
3. Se a pauta precisa de bairro, junte setores até ter centenas de respostas, ou use a área de ponderação, e
   diga no texto a que área o número se refere.
4. A mesma conta vale para pesquisa de opinião: o recorte de uma faixa de idade ou de uma região pode ter poucas
   dezenas de entrevistados. O número está na ficha técnica.

**Frase pronta (da calculadora):** No recorte, 19 dos 447 domicílios responderam ao questionário da amostra:
cada resposta vale 5 pontos percentuais. Um resultado de 30% pode ir, na prática, de 10% a 50%. Por isso o
IBGE não publica a amostra por setor.

---

## 4. Referências

- COCHRAN, William G. *Sampling techniques*. 3. ed. New York: Wiley, 1977. (Correção para população finita e
  tamanho de amostra.)
- BOLFARINE, Heleno; BUSSAB, Wilton O. *Elementos de amostragem*. São Paulo: Blucher, 2005.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). Censo Demográfico 2022: número de domicílios
  particulares permanentes ocupados na amostra por setor censitário. FTP do IBGE, 26 nov. 2026.
  [Link](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios_Outros/)
- No Guia de Fontes Digitais, os cartões dos Agregados por setores, dos moradores em domicílios coletivos e
  dos Microdados do Censo 2022 (revisão 31, 19 dez. 2026).
  [Link](https://araujofamilia.github.io/guia-fontes-digitais/guia-fontes-digitais.html)

---

## 5. Calculadora correspondente

Aba **24. Quanto vale uma casa na amostra** da
[planilha Matemática para jornalistas](https://docs.google.com/spreadsheets/d/1jrfcCP99HSOesn4piZw5RLjGw7lv5gr2wSgcwee_IOk/edit#gid=240024):
peso e margem num recorte (A), amostra necessária para uma margem (B), quantos setores somar (C), a cidade
inteira para comparar (D) e frase pronta (E).

Caso comentado no blog: [Quanto vale uma casa na amostra do Censo](https://professorarturaraujo.com/?p=4782)
(publicação em 1º de janeiro de 2027).

---

*Texto produzido com apoio de IA, sob supervisão do professor Artur Araújo.*

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
