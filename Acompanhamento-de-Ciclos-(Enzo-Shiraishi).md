## Ciclo 1 (10/10 - 16/10)

Durante esse ciclo, estudamos os conteúdos recomendados na [discussão](https://github.com/kworkflow/kworkflow/discussions/476) do repositório principal do kernel-workflow para nos familiarizarmos com as tecnologias envolvidas (_shell scripting_, ssh, samba e QEMU), o processo de teste e _deploy_ do kernel Linux e a própria ferramenta. Na Segunda, Quarta e Quinta Feira todos nos reunimos pelo Discord e estudamos os materiais paralelamente para tirarmos dúvidas sobre o conteúdo.

## Ciclo 2 (17/10 - 23/10)

Durante esse ciclo, fizemos um levantamento de características úteis da linguagem bash que o grupo poderia usar no projeto. Fizemos dois encontros síncronos: na Quarta Feira no horário da aula onde alinhamos as dúvidas entre os membros do grupo e foi decidido atuar primeiro na *Issue* [#458](https://github.com/kworkflow/kworkflow/issues/458) e na Quinta Feira entre 19:00-22:00 onde criamos uma prova de conceito para a *Issue* e pedimos um *code review* através do *Pull Request* [#487](https://github.com/kworkflow/kworkflow/pull/487).
Na mesma semana os colaboradores do projeto aprovaram nosso protótipo, então completamos a feature e pedimos revisão, que ficou como débito técnico para o próximo ciclo.

## Ciclo 3 (24/10 - 13/11)

Durante esse ciclo, trabalhamos na *Issue* [#480](https://github.com/kworkflow/kworkflow/issues/480) com o objetivo de implementar apenas a mudança de funcionalidade na feature `statistics` para ser chamada a partir de `report` reutilizando o código já implementado no projeto e criamos o *Pull Request* [#506](https://github.com/kworkflow/kworkflow/pull/506). Porém concluímos com os contribuidores do projeto que era melhor antes de trazer essa mudança concluir a *Issue* [#479](https://github.com/kworkflow/kworkflow/issues/479), que propõe refatorar o funcionamento dessa feature visando padronizar a implementação de `statistics` para evitar retrabalho. Além disso, os colaboradores do projeto revisaram o último *Pull Request* aberto e propuseram algumas melhorias, que foram implementamos e assim o *Pull Request* foi aceito e fechado.

## Ciclo 4 (14/11 - 29/11)

Durante esse ciclo, refatoramos o funcionamento `statistics`, padronizando seu funcionamento como é feito nas demais features atualmente. Porém, para trabalhar na *Issue* [#480](https://github.com/kworkflow/kworkflow/issues/480) concluímos que seria necessário refatorar a feature `report` também, então criamos a *Issue* [#507](https://github.com/kworkflow/kworkflow/issues/507), refatoramos a feature `report` e atualizamos o *Pull Request* [#506](https://github.com/kworkflow/kworkflow/pull/506). Os colaboradores do projeto revisaramo o código e além das melhorias pontuais, sugeriram futuramente trazermos compatibilidade entre as opções `--statistics` e `--output`, que na nova implementação das features estavam incompatíveis. Para atuar futuramente nisso criamos a *Issue* [#523](https://github.com/kworkflow/kworkflow/issues/523).

## Ciclo 5 (30/11 - 10/12)

Durante esse ciclo atuamos nas melhorias propostas no *Pull Request* [#506](https://github.com/kworkflow/kworkflow/pull/506), e implementamos a *Issue* [#523](https://github.com/kworkflow/kworkflow/issues/523) no *Pull Request* [#525](https://github.com/kworkflow/kworkflow/pull/525).