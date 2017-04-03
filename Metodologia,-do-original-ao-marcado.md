Textos oficiais são delicados porque não pode ser adulterados ou "adaptados". Se o original não está no formato e estrutura que precisamos, a transformação precisa ser fiel, auditável e endossada.

Esse compromisso com a *preservação precisa* do conteúdo e estrutura originais do texto, cria algumas restrições metodológicas, mas não é impedimento. A opção no Projeto QueriDO também foi manter formatos intermediários para auditorias intermediárias, e para suprir demandas de menor custo.

## Segmentação do Diário 

Um Diário Oficial é similar a uma revista, tem suas edições diárias, semanais ou mensais, que são fascículos independentes e, dentro de cada um desses documentos independentes há um conjunto de "matérias" (denominadas opcionalmente de "artigos"). Quando há a opção de se publicar sozinha a matéria, chamamos ela de "separata".

A segmentação do texto do fascículo em matérias é uma das [várias escalas de segmentação](https://en.wikipedia.org/wiki/Text_segmentation) a que se pode submeter um texto. Em alguns casos já chega tudo pronto da publicação oficial, mas via de regra não.

A identificação da matéria como documento autônomo, ou seja, a identificação da separata, deve ser realizada em conformidade com padrões. Foi convencionado o uso do padrão [URN LEX](https://en.wikipedia.org/wiki/Lex_(URN)) generalizado para qualquer matéria.

NOTA: ver também [discussão 38](https://github.com/okfn-brasil/queriDO/issues/38).

## Fontes originais não-HTML 

Existem duas situações onde não haverá "HTML origial", 

1. Quando não existe uma representação "HTML oficial". <br/>Por exemplo o município de São Paulo até inicio de 2017 ainda não oferecia o seu DOM em formato adequado.

2. Quando existe mas ela ainda não se encontra disponível (conversão não-homologada). <br/>Por exemplo para São Paulo, se comprovarmos que o conteúdo estruturado fornecido pela Imprensa do Estado é exatamente, e sempre, o mesmo que o PDF, então poderemos usa-lo, como faz o Diário Livre.

A rigor, todo o legado de documentos digitais oficiais brasileiros, está em PDF. A transformação PDF-para-Texto (formato `plain/text`) é em geral existente, mas perdem-se elementos relevantes da diagramação.
 
## Documento HTML original
Transformado em *HTML5 UTF-8 poliglota* (XML) pelo TrazDia. Exceto pela normalização, toda a informação e representações originais são preservadas. 

No caso de CSS e imagem, ainda é considerada representação original a tabela de conversão das referências para apontar para objetos válidos, por referência relativa.

## Documento limpo

Apesar de ser possível "limpar" com algoritmos simples, tais com a função `strip_tags()` do PHP, limpar requer análise prévia da formatação CSS e alguns cuidados antes de remover por exemplo espaços. 

Antes de fixar a estrutura, a sequência de objetos é também fixada com IDs sequencias:

| Elemento      | Tag HTML5     | Notas  |
| ------------- |:-------------:| ------:|
| parágrafo     | `p`           | texto livre contendo outras tags de formatação (ex. negrito).|
| tabela        | `table`       | objeto externo ou interno |
| linha de tabela        | `tr`       |  |
| figura        | `figure`      | objeto externo |
| título        | `h1`, `h2`,... `h5`      | texto com formatação limitada |
| bloco de citação | `blockquote`      | pode conter parágrafos |
| bloco preformatado | `pre`      | não pode ter os espaços adulterados |
| bloco de código        | `code`      | similar a `pre` |
| bloce de itemização | `ul`, `ol`    | contendo itens `li` |

Alguns outros elementos podem ver a ser preservados quando utilizados consistentemente pelo documento original

| Elemento      | Tag HTML5     | Notas  |
| ------------- |:-------------:| ------:|
| artigo        | `article`      | usualmente semântica de [JATS `body`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/body.html), podendo também assumir papel de [`article`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html), [`sub-article`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sub-article.html) ou [`app-group`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/app-group.html)   |
| seção        | `section`      | semântica de [JATS `sec`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sec.html),  válido quando utilizado consistentemente pelo texto original. |
| cabeçalho    | `header`      | semântica de [JATS `front`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/front.html),  válido quando utilizado consistentemente pelo texto original |
| rodapé       | `footer`      | efeito de [JATS `back`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/back.html),   válido quando utilizado consistentemente pelo texto original. ver tb [exemplos ISO-STS](http://www.iso.org/schema/isosts/v1.1/doc/index.html). |

Por fim, marcações de texto tais como negrito e itálico devem ser preservadas, mas não requerem ID. Sumarizando as tags restantes: `<sub> <sup> <b> <i> <u> <br> <li> <td> <q> <tt> <a>`. Algumas como a âncora (`a`) podem ser eliminadas em caso de link inconsistente (ex. efeito visual ou navegação do site). 

Cabe ao texto limpo também preservar, para estatísticas e algoritmos de reconhecimento de padrões do original.

* garantir a fidelidade à intensão do original:
   * preservar o atributo *class*  
   * através de conversão de todos as "diretivas CSS aplicáveis" em atributos style, obter bolds, itálicos e indicadores *class* adicionais (de titulo em destaque, conversão para maiúsculas, etc.). Ver bibliotecas ?? em uso para esse fim.  

* preservar atributos  class 
* preservar tags `div` que possam ser indicadores de apêndices, grupos de matéria distintos, seções, etc.  

## Comprovação da integridade e autenticidade


NOTA: ver também [discussão 39](https://github.com/okfn-brasil/queriDO/issues/39).

