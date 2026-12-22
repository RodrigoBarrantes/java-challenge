# **Gerenciador de Tarefas — Task Manager API**

> Projeto de estudo para consolidar fundamentos de Java Backend e desenvolver uma API REST com Spring Boot, evoluindo progressivamente de uma aplicação simples para uma aplicação com persistência em banco de dados e testes automatizados

## **1\. Sobre o projeto**

O objetivo deste projeto é desenvolver uma API para gerenciamento de tarefas pessoais.

A aplicação **permitirá** cadastrar tarefas, consultar tarefas existentes, atualizar suas informações, marcar tarefas como concluídas e excluir tarefas.

O projeto foi pensado para desenvolvedores iniciantes em Java Backend. A implementação deve acontecer por etapas, permitindo que cada funcionalidade seja construída, testada e compreendida antes da introdução de novos conceitos.

**O foco não é apenas fazer a aplicação funcionar. É compreender como uma aplicação backend é estruturada, como recebe requisições HTTP, processa regras de negócio e armazena informações.**

Ao final, o projeto deverá servir como material de portfólio e como base para explicar conceitos fundamentais em entrevistas técnicas para vagas de desenvolvedor Java Backend Júnior.

## **2\. Objetivos de aprendizagem**

Durante o desenvolvimento, você deverá praticar:

* Fundamentos da linguagem Java e orientação a objetos.  
* Organização de classes e separação de responsabilidades.  
* Criação de APIs REST com Spring Boot.  
* Uso de métodos HTTP e códigos de status.  
* Recebimento e retorno de dados em JSON.  
* Injeção de dependências.  
* Implementação de operações CRUD.  
* Validação de dados e tratamento de erros.  
* Persistência com PostgreSQL e Spring Data JPA.  
* Testes automatizados com JUnit e Mockito.  
* Controle de versão com Git e documentação com README.

Não é necessário dominar todos esses assuntos antes de começar. Eles serão introduzidos conforme a aplicação evoluir.

## **3\. Escopo funcional**

A aplicação deverá trabalhar com uma entidade principal: `Tarefa`.

Cada tarefa deverá possuir os seguintes atributos:

| Atributo | Tipo conceitual | Descrição |
| ----- | ----- | ----- |
| `id` | Identificador numérico | Identifica exclusivamente cada tarefa. |
| `titulo` | Texto | Nome ou título da tarefa. |
| `descricao` | Texto | Detalhes opcionais sobre a tarefa. |
| `concluida` | Booleano | Indica se a tarefa foi concluída. |

O identificador deverá ser gerado automaticamente pela aplicação ou pelo banco de dados, conforme a etapa de implementação.

Uma tarefa recém-criada deverá começar com `concluida = false`.

A descrição poderá ser vazia, mas o título será obrigatório. O título também não poderá conter apenas espaços em branco.

Não implemente usuários, autenticação, categorias, notificações ou compartilhamento de tarefas nesta primeira versão. Essas funcionalidades não são necessárias para atingir os objetivos de aprendizagem propostos.

## **4\. Tecnologias**

As tecnologias previstas para o projeto são:

* **Java 21:** linguagem de programação.  
* **Spring Boot:** framework para criação da aplicação backend.  
* **Maven:** gerenciamento de dependências e execução do projeto.  
* **Spring Web:** construção dos endpoints REST.  
* **Spring Data JPA:** acesso aos dados por meio de repositórios.  
* **Hibernate:** implementação de persistência baseada em JPA.  
* **PostgreSQL:** banco de dados relacional.  
* **Jakarta Validation:** validação dos dados recebidos.  
* **JUnit e Mockito:** testes automatizados.  
* **Git e GitHub:** controle de versão e publicação do projeto.  
* **Postman:** testes manuais das requisições HTTP.

As dependências deverão ser adicionadas conforme cada etapa exigir. Não é necessário configurar o banco de dados ou instalar bibliotecas de teste na primeira versão.

A aplicação poderá ser criada pelo [Spring Initializr](https://start.spring.io/).

## **5\. Evolução do projeto**

O desenvolvimento deverá seguir as etapas abaixo, mantendo uma aplicação funcional ao final de cada uma.

### **Etapa 1 — Modelo de tarefa em Java**

**Objetivo:** construir o modelo do domínio sem utilizar Spring Boot.

Implemente uma classe `Tarefa` contendo os atributos definidos na seção anterior.

Requisitos:

* Criar a classe com seus atributos.  
* Definir um construtor apropriado.  
* Aplicar encapsulamento.  
* Criar métodos de acesso necessários.  
* Representar uma tarefa por meio de um objeto Java.  
* Criar um programa simples para instanciar e exibir tarefas.

Nesta etapa, não é necessário criar uma API nem utilizar banco de dados.

**Entregável:** uma aplicação Java simples capaz de criar e manipular objetos do tipo `Tarefa`.

**Critérios de conclusão:**

* É possível criar objetos com diferentes dados.  
* É possível consultar os atributos de uma tarefa.  
* O desenvolvedor consegue explicar a diferença entre classe e objeto.  
* O código não depende de Spring Boot.

### **Etapa 2 — Gerenciamento em memória**

**Objetivo:** implementar as operações principais utilizando estruturas de dados Java.

Crie uma estrutura responsável por armazenar temporariamente as tarefas. Utilize uma coleção adequada, como `ArrayList`, e implemente as operações de gerenciamento.

Requisitos:

* Cadastrar uma tarefa.  
* Listar todas as tarefas.  
* Buscar uma tarefa pelo identificador.  
* Atualizar os dados de uma tarefa.  
* Marcar uma tarefa como concluída.  
* Excluir uma tarefa.  
* Garantir que cada tarefa tenha um identificador único durante a execução.

Não é necessário utilizar um banco de dados nesta etapa. Os dados poderão ser perdidos quando o programa for encerrado.

**Entregável:** um programa Java que execute o CRUD básico de tarefas.

**Critérios de conclusão:**

* Todas as operações funcionam corretamente.  
* Uma tarefa inexistente não é atualizada nem excluída silenciosamente.  
* O identificador de uma tarefa não é confundido com sua posição na lista.  
* O desenvolvedor consegue explicar como os dados são armazenados e recuperados.

### **Etapa 3 — Primeira API REST com Spring Boot**

**Objetivo:** disponibilizar as funcionalidades por meio de requisições HTTP.

Crie uma aplicação Spring Boot e exponha endpoints para manipular tarefas.

Nesta etapa, os dados ainda poderão ficar em memória.

Endpoints obrigatórios:

| Método | Endpoint | Resultado esperado |
| ----- | ----- | ----- |
| GET | `/tarefas` | Retornar todas as tarefas. |
| GET | `/tarefas/{id}` | Retornar uma tarefa específica. |
| POST | `/tarefas` | Cadastrar uma tarefa. |
| PUT | `/tarefas/{id}` | Atualizar uma tarefa existente. |
| DELETE | `/tarefas/{id}` | Excluir uma tarefa existente. |

Requisitos:

* Criar um controller REST.  
* Receber os dados de cadastro e atualização em JSON.  
* Retornar os dados em JSON.  
* Utilizar os métodos HTTP apropriados.  
* Permitir testar os endpoints com Postman ou Insomnia.  
* Retornar uma resposta adequada quando uma tarefa não existir.

Para o cadastro, utilize o seguinte formato de entrada:

```json
{  
  "titulo": "Estudar Spring Boot",  
  "descricao": "Criar a primeira API REST"  
}
```

A resposta deverá incluir o identificador gerado e o status inicial da tarefa.

Para uma tarefa criada com sucesso, utilize `201 Created`. Para consultas bem-sucedidas, utilize `200 OK`. Uma consulta a um identificador inexistente deverá retornar `404 Not Found`.

**Entregável:** uma API REST funcional, executada localmente e testável por um cliente HTTP.

**Critérios de conclusão:**

* Os cinco endpoints estão disponíveis.  
* As requisições e respostas utilizam JSON corretamente.  
* Os códigos HTTP correspondem ao resultado das operações.  
* O desenvolvedor consegue explicar o que é um endpoint e como uma requisição chega ao controller.

### **Etapa 4 — Organização em camadas e regras de negócio**

**Objetivo:** separar as responsabilidades da aplicação e preparar o código para crescer.

Organize a aplicação em três componentes principais:

* `TarefaController`: recebe requisições HTTP e produz respostas.  
* `TarefaService`: executa as regras de negócio.  
* `TarefaRepository`: abstrai o acesso aos dados.

Nesta etapa, o repository ainda poderá utilizar uma coleção em memória. Não é necessário introduzir JPA antes de compreender a separação das responsabilidades.

Requisitos:

* Mover as operações de gerenciamento para o service.  
* Manter o controller responsável pela comunicação HTTP.  
* Introduzir injeção de dependências, preferencialmente por construtor.  
* Definir um comportamento consistente para identificadores inexistentes.  
* Impedir o cadastro de tarefas com títulos inválidos.  
* Centralizar o tratamento de erros HTTP.  
* Evitar duplicação desnecessária de código.

O título será inválido se estiver ausente, vazio ou contiver apenas espaços em branco. A descrição poderá ser opcional.

Utilize Jakarta Validation para validar os dados recebidos e implemente tratamento apropriado para erros de validação e recursos inexistentes.

Respostas esperadas:

| Situação | Código HTTP |
| ----- | ----- |
| Consulta ou atualização realizada com sucesso | `200 OK` |
| Tarefa criada com sucesso | `201 Created` |
| Tarefa excluída com sucesso, sem corpo na resposta | `204 No Content` |
| Dados enviados inválidos | `400 Bad Request` |
| Tarefa não encontrada | `404 Not Found` |

A resposta de exclusão deverá ser `204 No Content` quando a operação for concluída com sucesso.

**Entregável:** uma API organizada em camadas, com regras de negócio separadas da comunicação HTTP e tratamento consistente de erros.

**Critérios de conclusão:**

* O controller não contém toda a lógica de negócio.  
* O service pode ser compreendido sem depender diretamente dos detalhes HTTP.  
* As dependências são gerenciadas pelo Spring.  
* Entradas inválidas produzem respostas apropriadas.  
* O desenvolvedor consegue explicar a responsabilidade de cada camada.

### 

### **Etapa 5 — Persistência com PostgreSQL**

**Objetivo:** substituir o armazenamento em memória por um banco de dados relacional.

Configure o PostgreSQL e integre a aplicação com Spring Data JPA.

Requisitos:

* Criar a configuração de conexão com o banco.  
* Mapear `Tarefa` como uma entidade persistente.  
* Definir a chave primária e a geração do identificador.  
* Criar um repository utilizando `JpaRepository`.  
* Adaptar o service para consultar e modificar os dados persistidos.  
* Garantir que as operações CRUD utilizem o banco de dados.  
* Manter as validações e o tratamento de erros já implementados.  
* Configurar a criação e atualização do esquema de forma apropriada para o ambiente de desenvolvimento.

O identificador deverá ser gerado pelo mecanismo de persistência. A aplicação não deverá depender de um contador manual para identificar registros.

Após reiniciar a aplicação, as tarefas cadastradas deverão continuar disponíveis.

As credenciais do banco não deverão ser publicadas no repositório. Utilize configuração externa ou variáveis de ambiente quando apropriado.

**Entregável:** uma API que persiste tarefas em PostgreSQL e recupera os registros armazenados.

**Critérios de conclusão:**

* As operações CRUD funcionam com o banco conectado.  
* Os dados persistem após reiniciar a aplicação.  
* O identificador é gerado corretamente.  
* O desenvolvedor consegue explicar a relação entre entidade, repository, JPA e banco de dados.

### **Etapa 6 — Testes automatizados**

**Objetivo:** verificar o comportamento da aplicação sem depender exclusivamente de testes manuais.

Implemente testes utilizando JUnit e as ferramentas de teste do Spring. Utilize Mockito quando apropriado para isolar dependências.

Requisitos:

* Testar as regras de negócio do service.  
* Testar o cadastro de tarefas.  
* Testar consultas por identificador.  
* Testar atualizações e exclusões.  
* Testar o comportamento para tarefas inexistentes.  
* Testar a rejeição de títulos inválidos.  
* Verificar os códigos HTTP e as respostas dos endpoints.  
* Incluir testes de integração para validar o funcionamento conjunto das principais partes da aplicação.

Os testes unitários do service deverão verificar a lógica de negócio isoladamente. Os testes de integração deverão verificar o comportamento da aplicação com suas dependências relevantes.

**Entregável:** uma suíte de testes automatizados que possa ser executada pelo Maven.

**Critérios de conclusão:**

* Os testes podem ser executados sem intervenção manual.  
* Os principais fluxos de sucesso e erro estão cobertos.  
* Uma falha de teste permite identificar o comportamento incorreto.  
* O desenvolvedor consegue explicar a diferença entre teste unitário e teste de integração.

### **Etapa 7 — Finalização para portfólio**

**Objetivo:** tornar o projeto compreensível para outra pessoa e apresentável em uma entrevista.

Requisitos:

* Organizar o código e remover implementações temporárias desnecessárias.  
* Revisar os nomes de classes, métodos e atributos.  
* Garantir que a aplicação possa ser executada seguindo as instruções do README.  
* Documentar as tecnologias e dependências utilizadas.  
* Registrar exemplos de requisições e respostas.  
* Documentar os requisitos necessários para executar o projeto.  
* Publicar o código no GitHub com histórico de commits compreensível.  
* Executar a suíte de testes antes de considerar o projeto concluído.

O README deverá explicar como configurar o ambiente, iniciar a aplicação e testar os endpoints.

**Entregável:** uma API funcional, documentada, testada e publicada em um repositório GitHub.

**Critérios de conclusão:**

* Outra pessoa consegue executar a aplicação seguindo a documentação.  
* Os endpoints podem ser testados sem precisar conhecer previamente o código.  
* O desenvolvedor consegue demonstrar os fluxos principais.  
* O desenvolvedor consegue explicar as decisões de implementação e reconhecer as limitações do projeto.

## **6\. Contrato esperado da API**

Ao final da etapa 5, os endpoints deverão seguir o contrato descrito abaixo.

### **6.1 Listar tarefas**

**Requisição**

GET /tarefas

**Resultado esperado:** `200 OK`, com uma lista de tarefas em JSON.

Se não houver tarefas cadastradas, a API deverá retornar uma lista vazia, e não um erro.

### **6.2 Consultar tarefa por identificador**

**Requisição**

GET /tarefas/1

**Resultado esperado:** `200 OK`, com os dados da tarefa encontrada.

Se o identificador não existir, deverá retornar `404 Not Found`.

### **6.3 Cadastrar tarefa**

**Requisição**

POST /tarefas  
Content-Type: application/json

Corpo:
```json
{  
  "titulo": "Estudar Java",  
  "descricao": "Praticar orientação a objetos"  
}
```

**Resultado esperado:** `201 Created`, com a representação da tarefa criada e seu identificador.

O campo `concluida` deverá começar como `false`.

### **6.4 Atualizar tarefa**

**Requisição**

PUT /tarefas/1  
Content-Type: application/json

Corpo:

```json
{  
  "titulo": "Estudar Java e Spring Boot",  
  "descricao": "Praticar a construção de APIs"  
}
```

**Resultado esperado:** `200 OK`, com os dados atualizados.

O endpoint deverá substituir os dados editáveis da tarefa conforme o contrato definido. O identificador não poderá ser alterado pelo corpo da requisição.

Se a tarefa não existir, deverá retornar `404 Not Found`.

### **6.5 Excluir tarefa**

**Requisição**

DELETE /tarefas/1

**Resultado esperado:** `204 No Content`, sem corpo na resposta.

Se a tarefa não existir, deverá retornar `404 Not Found`.

### **6.6 Marcar tarefa como concluída**

Para manter o escopo inicial simples, a conclusão poderá ser atualizada por meio do endpoint `PUT`, enviando `concluida: true` no corpo da requisição.

Uma melhoria opcional será criar um endpoint específico para essa ação, como `PATCH /tarefas/{id}/concluir`. Essa extensão não é obrigatória para concluir o projeto.

## **7\. Estrutura esperada do projeto**

A estrutura abaixo representa o estado esperado após a separação em camadas:

gerenciador-tarefas/  
├── src/  
│   ├── main/  
│   │   ├── java/  
│   │   │   └── com/exemplo/tarefas/  
│   │   │       ├── controller/  
│   │   │       ├── service/  
│   │   │       ├── repository/  
│   │   │       ├── model/  
│   │   │       ├── exception/  
│   │   │       └── TarefasApplication.java  
│   │   └── resources/  
│   │       └── application.properties  
│   └── test/  
├── pom.xml  
├── .gitignore  
└── README.md

Essa estrutura é uma referência, não uma exigência rígida. O importante é manter responsabilidades claras e evitar a criação de classes ou pacotes sem necessidade.

## **8\. Funcionalidades fora do escopo inicial**

As funcionalidades abaixo não fazem parte dos requisitos obrigatórios:

* Cadastro e autenticação de usuários.  
* Autorização e controle de acesso.  
* JWT e OAuth2
* Interface web ou aplicativo mobile.  
* Categorias e etiquetas.  
* Compartilhamento de tarefas.  
* Notificações por e-mail.  
* Agendamento de tarefas.  
* Microsserviços.  
* Mensageria.  
* Docker e Kubernetes.  
* Implantação em nuvem.

Esses recursos poderão ser considerados em versões futuras, depois que os fundamentos estiverem consolidados.

Não adicione uma tecnologia apenas para aumentar a lista do currículo. Cada extensão deverá resolver uma necessidade clara e ser compreendida antes de ser implementada.

## **9\. Regras de desenvolvimento**

Durante a execução do projeto, siga estas orientações:

1. Implemente uma etapa por vez.  
2. Não avance enquanto os critérios de conclusão da etapa atual não forem atendidos.  
3. Faça commits pequenos e descritivos no Git.  
4. Teste cada funcionalidade assim que ela for implementada.  
5. Consulte a documentação oficial quando necessário, sem depender exclusivamente de tutoriais.  
6. Ao encontrar um erro, leia a mensagem e investigue sua causa antes de copiar uma solução.  
7. Evite adicionar bibliotecas que não tenham uma finalidade clara.  
8. Registre decisões relevantes e dificuldades encontradas.  
9. Não copie implementações completas sem conseguir explicá-las.  
10. Mantenha a aplicação executável ao final de cada etapa.

Se uma funcionalidade parecer complexa demais, divida-a em tarefas menores. Por exemplo, antes de implementar todo o CRUD, implemente apenas o endpoint de listagem e verifique se ele retorna uma lista vazia corretamente.

## **10\. Desafios opcionais**

Após concluir os requisitos obrigatórios, considere as seguintes extensões, nesta ordem:

**Nível 1 — Consultas e filtros**

* Filtrar tarefas por status de conclusão.  
* Ordenar tarefas por título.  
* Buscar tarefas por parte do título.

**Nível 2 — Evolução da API**

* Implementar paginação.  
* Padronizar o formato das mensagens de erro.  
* Adicionar documentação interativa com OpenAPI/Swagger.

**Nível 3 — Qualidade e manutenção**

* Adicionar DTOs para separar o contrato HTTP da entidade persistida.  
* Introduzir migrações de banco de dados com uma ferramenta como Flyway.  
* Aumentar a cobertura de testes dos fluxos críticos.

**Nível 4 — Preparação para ambientes reais**

* Criar um ambiente reproduzível com Docker Compose.  
* Configurar variáveis de ambiente para diferentes ambientes.  
* Publicar a API em um serviço de hospedagem.

Essas extensões são opcionais. A prioridade continua sendo dominar a aplicação básica.

## **11\. Preparação para entrevista técnica**

Ao concluir o projeto, você deverá conseguir explicar, com exemplos retirados do próprio código:

* Como uma requisição HTTP percorre a aplicação.  
* Por que o controller, o service e o repository possuem responsabilidades distintas.  
* Como o Spring Boot configura e inicia a aplicação.  
* O que é injeção de dependências.  
* Como o CRUD foi implementado.  
* Como a API diferencia uma requisição inválida de um recurso inexistente.  
* Como os dados são persistidos no PostgreSQL.  
* Qual é a função do JPA e do Hibernate.  
* Como os testes verificam o comportamento do sistema.  
* Quais limitações ainda existem e como você evoluiria a aplicação.

Como exercício final, escolha uma alteração pequena que não esteja pronta, implemente-a sem seguir um tutorial passo a passo e explique a solução em voz alta.

## **12\. Definição de pronto**

O projeto será considerado concluído quando:

* Todos os endpoints obrigatórios estiverem implementados.  
* Os dados forem persistidos no PostgreSQL.  
* As validações e o tratamento de erros estiverem funcionando.  
* Os testes automatizados estiverem passando.  
* A documentação de execução estiver completa.  
* O repositório estiver publicado no GitHub.  
* O desenvolvedor conseguir executar e demonstrar a API.  
* O desenvolvedor conseguir explicar as principais decisões técnicas sem depender de uma leitura linha a linha do código.

## **Resultado esperado**

Ao final, você terá desenvolvido uma API REST de gerenciamento de tarefas com Java e Spring Boot, começando por conceitos básicos e adicionando complexidade de maneira controlada.

**O principal resultado não será a quantidade de funcionalidades, mas a capacidade de compreender, implementar, testar, manter e explicar uma aplicação backend pequena de ponta a ponta.**

