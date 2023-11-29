## 1. Introdução 
## 1.2 Finalidade
Este documento possui como finalidade a elucidação de questões relacionadas ao controle do fluxo de chaves dos laboratórios do IFPI Campus Angical.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
## 2. Visão dos Casos de Uso

| Ator  | Descrição |
| ------------- | ------------- |
| Segurança  | O segurança irá ter controle da entrada e saída das chaves. |
| Aluno  | O aluno irá ter facilidade para ter acesso as chaves.  |
| Monitor | O monitor irá ter a segurança em que a chaves não serão perdidas.   |
| Zelador | O zelador irá poder limpar o ambiente sem atrasos.  |

## Visão de Casos de Uso
![image](https://github.com/gllendags/mike1/assets/144694277/05b9f18e-0ca5-4320-a346-3cb01fe8e6d1)


## 2.1 Atores de Caso de Uso

| Ator  | Descrição |
| ------------- | ------------- |
| Segurança  | O segurança irá ter controle da entrada e saída das chaves. |
| Aluno  | O aluno irá ter facilidade para ter acesso as chaves.  |
| Monitor | O monitor irá ter a segurança em que a chaves não serão perdidas.   |
| Zelador | O zelador irá poder limpar o ambiente sem atrasos.  |

## 2.2 Descrições de caso de Uso
| Caso de Uso  | Descrição |
| ------------- | ------------- |
| UC01 - Controle das chaves | Acessar quem pegou.  |
| UC02 - Limpeza dos laboratórios | Não ter atraso para limpar   |
| UC03 - Devolução | Entrega das chaves com segurança |
## 3. Visão Lógica
## 3.1 Classe
![image](https://github.com/gllendags/mike1/assets/144694277/642adee8-1945-4094-83e9-7362bbfd30d8)
## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
![POSSE](https://github.com/gllendags/mike1/assets/144694277/11be0302-3460-40dd-b96e-e628f325fe83)
## 3.2.2 Lógica das Responsabilidades
Classe: Posse


**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.
* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Verificar se a chave está disponível.
* Verificar se a autorização do usuário para a posse da chave.


**Responsabilidade:** Em aberto() - Cadastrar a posse de uma chave para um usuário.
* Verificar as posses sem data de devolução.
* Criar uma listas de posse em aberto.
* Exibir os dados da chaves e usuários das lista de posses em aberto.






