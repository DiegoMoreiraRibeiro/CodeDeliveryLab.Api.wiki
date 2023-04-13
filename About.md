# Fluxo e Atividades para Colaboração
Todas as issue's estão listadas aqui: https://github.com/users/DiegoMoreiraRibeiro/projects/3/views/1

Cada issue é convertida em uma branch (Seguir a opção de criar uma branch partindo da issue). É importante atribuir, assinalar e movimentar cada atividade para evitar que mais de uma pessoa trabalhe na mesma issue.

As branches pegam como base para a development.

Todo pull request será analisado por pelo menos uma pessoa antes de ser acatado o merge para a development.

# Padrão
O esquema de pastas em um projeto Kotlin baseado nos princípios do Domain-Driven Design (DDD) pode ser organizado da seguinte forma:

![image](https://user-images.githubusercontent.com/10219888/231752181-16ecc3f5-fbb8-4591-b4a4-c507cd0573a5.png)


**controller**: Esta pasta contém classes de controladores que lidam com solicitações HTTP e fornecem respostas HTTP. Os controladores não contêm lógica de negócios. Eles se comunicam com as classes de serviço para lidar com as operações do usuário.

**domain**: Esta pasta contém classes de domínio que representam as entidades centrais do negócio e as regras de negócios que se aplicam a elas. O domínio é a parte mais importante do sistema e é a base para todas as outras camadas.

**entities**: Esta pasta contém classes de entidades que são mapeadas para as tabelas do banco de dados. Eles são responsáveis por armazenar e recuperar dados relacionados ao domínio.

**repository**: Esta pasta contém classes de repositório que são responsáveis por lidar com operações de banco de dados, como inserir, atualizar, excluir e recuperar dados. Eles se comunicam com as classes de entidade para armazenar e recuperar dados.

**services**: Esta pasta contém classes de serviço que contêm a lógica de negócios do sistema. Eles se comunicam com as classes de domínio para implementar as regras de negócios.

**utils**: Esta pasta contém classes de utilitários, como classes de configuração, classes de exceção personalizadas e classes de utilitários de validação, que são usadas em todo o projeto.

Essa é uma das formas de organizar as pastas em um projeto Kotlin baseado no DDD. No entanto, a _**organização pode variar de acordo com as necessidades do projeto e da equipe**_. O importante é manter a coesão entre as pastas e garantir que o projeto esteja bem organizado e fácil de entender.