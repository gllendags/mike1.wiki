## 1. Introdução.
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução do recebimento das chaves.
## 1.2 Escopo.
Este projeto tem como finalidade suprir a necessidade de controle de chaves e gerenciamento dos guardas referente as chaves dos laboratório.

A direção busca uma solução em software para substituir um sistema previamente implementado, sendo que, deve possuir como característica fundamental a confiabilidade.

O software, a ser implementado, deve monitorar a saída e entrada de chaves dos laboratório mantendo os responsáveis informados.
## Visão Geral
Este documento descreve os detalhes sobre as características do software Escola X a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas.
## 2. Posição
## 2.1 Oportunidade de Negócios
A forma como se dá o controle de chaves do laboratório, não se adequa às necessidades das coordenações. Isso ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter os dados relacionados e informar os responsáveis.

Nosso projeto visa solucionar este problema por meio da informatização do sistema de identificação das chaves.

## 2.2 Instrução do Problema
| O problema seria | A dificuldade no controle das informações quanto à vida acadêmica dos alunos |
| --- | --- |
| Que afeta | servidores e alunos |
| O problema seria | Dificuldade de controlar/monitorar entrega das chaves para os servidores  |
| cujo impacto | atrasar aulas, não ter limpezas dos ambientes, não saber com quem esta a chave, troca de fechadura, e uma boa solução seria = uma aplicação web/mobile para cadastro e dos responsáveis  |
## 2.3 Instrução de Posição do Produto

| Para  | O corpo discente e responsáveis |
| ------------- | ------------- |
| que  | necessita de uma ferramenta para o controle de chaves dos laboratórios da instituição.  |
| o (a) | a instituição é uma aplicação web. |
| que  | faz o controle e informatiza o controle de chaves dos alunos mantendo os monitores(as) cientes e aumentando o controle da guarita  |
| diferente do | método tradicional feito no cotidiano. |
| nosso produto  | é uma alternativa funcional para o problema existente. |
## 3. Descrição da Parte Interessada do Produto
## 3.1 Resumo da Parte Interessada
| Equipe de desenvolvimento| Descrição | Responsabilidade |
| :---         |     :---:      |          ---: |
| Equipe de Desenvolvimento   | Estudantes do Instituto Federal do Piauí Campus Angical     | Desenvolver e implementar o software    |
| Equipe de Gestão do Protejo     |  Estudantes do Instituto Federal do Piauí Campus Angical      | Gerir o desenvolvimento do produto identificando o problema e apontando os caminhos e soluções  |
| Clientes   | Docentes e Alunos     | Disponibilizar as informações sobre a posse das chaves     |
## 3.2 Principais Necessidades da Parte Interessada 
| Necessidade | Prioridade | Interesses | Solução Atual | Soluçao proposta  |
| :---         |     :---:      |          ---:  |          ---: |          ---: |
| Identificar a posse das chaves   | alta     | Manter o melhor controle das chaves    |  Método manual e ineficiente, anotando o nome de quem esta coma a posse da chave    |  Exercer uma gerência mais eficiente do fluxo das chaves.      | 
| Autorizar a entrega das chaves     | alta     | os professores terem acesso as chaves sem terem que se deslocar de um bloco para o outro    |  Ainda não há solução para essa necessidade  | Os responsáveis receberão um e-mail informando a autorização da posse da chave, além de a ferramenta web acessar o historio da posse.     |
## 4 Visão Geral do produto
## 4.1 Perspectiva do Produto 
 O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada, saída e o fluxo das chaves dentro e fora da instituição. As chaves sao catalogadas no software; os guardas, o pessoal da limpeza, professores e monitores podem marcar como "chave pega" na chave do deteve; no final do período de aulas o guarda responsável marca se foi entregue todas as chaves que foram pegas; caso não lhes forem entregues, no próprio software diz quem foi a última pessoa a pegar a chave.