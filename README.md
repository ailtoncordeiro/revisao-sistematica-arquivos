# Dados da revisão sobre explicabilidade na detecção de ameaças internas

Esta versão documenta o protocolo disponível, a seleção de 406 registros e a síntese dos 31 estudos incluídos. Os CSV usam vírgula, UTF-8 e aspas duplas. As siglas RQ1 a RQ5 correspondem a QP1 a QP5. A chave Study_ID identifica cada estudo de ART01 a ART31. O número corresponde aos dois dígitos iniciais da chave bibliográfica após o prefixo art.

## Conteúdo

- protocolo.txt reúne a expressão comum, as fontes, os critérios, o formulário e os totais de importação da exportação do Parsifal. E7 foi contabilizado na recuperação do texto completo.
- incluidos.bib contém as referências dos 31 estudos.
- extracao.csv contém uma linha por estudo e as respostas do formulário consolidado.
- codigos.csv define os 122 códigos e suas regras de aplicação.
- codificacao.csv contém as 961 atribuições de códigos, com respostas e evidências registradas na matriz. A célula-fonte remete à aba Articles da matriz original. A coluna Study_ID foi acrescentada à esquerda em extracao.csv. Os trechos de evidência podem ser sínteses dos revisores e não devem ser tratados automaticamente como citações literais.
- frequencias.csv apresenta contagens por código. A coluna percentual está em escala de 0 a 1. Multiplique por 100 e arredonde para uma casa decimal.
- cruzamentos.csv apresenta análises descritivas adicionais das Seções 7.5 e 8.1. Cada linha contém os identificadores em comum entre o subgrupo e o código examinado. Os denominadores são 7 para LST03 e 20 para TEC01.

## Verificação

Para reproduzir as frequências, agrupe codificacao.csv por Código e conte Study_ID distintos. Inclua códigos ausentes com zero. Para os cruzamentos, restrinja os identificadores aos estudos com TEC01 (SHAP) ou LST03 (sem discussão específica de limitações) e conte os estudos com cada código de RQ4 e RQ5. Uma avaliação registrada em estudo que combina métodos pode abranger apenas parte dos métodos empregados.

## Seleção e recuperação

O arquivo selecao.csv contém os 406 registros de articles.xls na ordem da exportação de seleção do Parsifal. O arquivo nao_recuperados.csv é o subconjunto de nove registros com E7. Não somar esses registros novamente.

- Os campos source, title, author, year, journal, document_type, doi e status vêm da exportação. Os títulos tiveram entidades HTML convertidas em caracteres. Foram preservados os metadados disponíveis, inclusive anos bibliográficos e campos vazios. Treze registros não têm DOI informado. A base indicada é a do registro, sem presumir indexação exclusiva ou local de acesso ao texto.
- O campo criterio abrevia selection_criteria pelo código E1 a E7 do protocolo. A exportação não atribuiu critérios aos aceitos e duplicados. Nenhum registro recebeu E6. Isso não informa se houve filtros de idioma nas plataformas.
- O campo registro identifica a linha de dados na exportação, de REG001 a REG406. Para os 47 duplicados, registro_mantido aponta para a única ocorrência não duplicada encontrada por DOI sem distinção de caixa ou por título normalizado. Esse vínculo foi reconstruído.
- Study_ID identifica os 31 incluídos (ART01 a ART31) e os oito excluídos após leitura integral (EXC01 a EXC08). O vínculo foi reconstruído comparando os títulos da relação de 39 textos com as ocorrências não duplicadas. A normalização preservou letras de a a z e dígitos, sem distinção de caixa. Os 31 títulos aceitos também correspondem à matriz de extração.
- O campo fluxo foi reconstruído porque o status final do Parsifal não separa as etapas. Os 328 rejeitados incluem 311 exclusões na triagem, nove casos E7 e oito exclusões após leitura integral. Para estas últimas, os critérios do Parsifal prevalecem sobre a reconstrução provisória. EXC02 consta como E2 e EXC07 como E4. O resultado é de três E2 e cinco E4. Os 31 incluídos permanecem os mesmos.
- O suplemento não contém textos integrais, resumos, contas de usuários, histórico de consultas por plataforma ou anotações individuais de revisores. A seleção informa decisões finais. Ela não documenta tentativas de acesso nem permite inferir os filtros originais da busca.
