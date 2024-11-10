**Sistema de Gestão de Consultas Médicas**


* Introdução (Home)
O Sistema de Gestão de Consultas Médicas é uma aplicação web desenvolvida para auxiliar clínicas e consultórios médicos na organização e no gerenciamento de suas consultas. A plataforma permite o cadastro de pacientes, médicos e consultas, fornecendo uma interface fácil de usar para gerenciar informações essenciais para o funcionamento eficiente de um ambiente médico.


**Página de Login - MedAgenda**
A página de login do MedAgenda permite que administradores autentiquem suas contas. Com uma interface amigável, o usuário pode inserir seu e-mail e senha, além de optar por "Lembrar-me" para logins futuros. Caso o usuário não possua uma conta, há um link para registro. Ao clicar em "Login", o sistema processa as credenciais e redireciona o usuário ao dashboard em caso de sucesso. 
![image](https://github.com/user-attachments/assets/31d79f43-271a-47a6-9377-8b0e75e54922)


* Explicação das Opções Laterais
![image](https://github.com/user-attachments/assets/37c6d455-bbff-4268-a921-4a615474a749)
* Dashboard: A tela principal do sistema, exibindo um resumo geral, incluindo o total de consultas, pacientes e médicos. Aqui, os usuários podem visualizar rapidamente informações relevantes sobre o estado atual do sistema.


![image](https://github.com/user-attachments/assets/5bb89fb9-ce90-4ceb-8a55-fb69741eed32)
* Cadastro: Área destinada ao cadastro de novos usuários, administradores ou profissionais de saúde no sistema. Esta seção permite criar contas com diferentes permissões e funções dentro da plataforma.

![image](https://github.com/user-attachments/assets/51990b09-d31f-4bef-a146-4d90a9f6bbb2)
* Pacientes: Permite visualizar, adicionar e gerenciar informações de pacientes. Inclui o histórico de consultas e dados de contato, facilitando o acompanhamento dos pacientes cadastrados no sistema.

![image](https://github.com/user-attachments/assets/308172da-dd62-4642-ae49-1e834ad8babc)
* Médicos: Similar à seção de pacientes, esta área permite gerenciar o cadastro de médicos, visualizando especialidades, horários de atendimento e outros detalhes importantes.

![image](https://github.com/user-attachments/assets/dfccdd1b-1b17-4d6a-9ccf-ffaafce5c648)
* Consultas: A seção de consultas possibilita o agendamento e gerenciamento de consultas. Aqui, é possível criar novas consultas, verificar consultas já agendadas e possivelmente visualizar informações sobre consultas passadas.


* Logout: Encerra a sessão do usuário, levando-o de volta à tela de login, garantindo a segurança dos dados, especialmente em dispositivos compartilhados.

Essas opções laterais permitem uma navegação intuitiva e completa, facilitando o gerenciamento das informações de saúde no sistema Med Agenda.

* Visualização das Opções Laterais
Abaixo estão imagens que ilustram cada uma das principais opções laterais do sistema Med Agenda. Essas capturas de tela fornecem uma visão detalhada das interfaces, permitindo que o usuário compreenda melhor o layout e a funcionalidade de cada seção.

* Dashboard
O Dashboard oferece uma visão geral do sistema, incluindo o número total de consultas, pacientes e médicos. É a tela principal e inicial do sistema.


* Cadastro
A área de cadastro permite a criação de novos registros de usuários, médicos e administradores. Essa seção é usada para gerenciar as contas e permissões.


* Pacientes
Na seção de pacientes, é possível visualizar a lista de todos os pacientes cadastrados, além de gerenciar informações como histórico médico e detalhes pessoais.


* Médicos
A seção de médicos permite gerenciar os registros de profissionais de saúde, incluindo suas especialidades, horários de atendimento e outras informações importantes.


* Consultas
Nesta seção, é possível criar, visualizar e gerenciar consultas médicas. O usuário pode agendar novas consultas, conferir detalhes e editar informações conforme necessário.


* Logout
A opção de logout finaliza a sessão do usuário, levando-o de volta para a tela de login e garantindo a segurança dos dados ao encerrar a sessão ativa.


**Frontend/Backend**

* Backend: Desenvolvido com Hibernate para manipulação de banco de dados, facilitando a persistência e recuperação dos dados. O backend foi implantado utilizando Docker, garantindo uma implantação consistente e escalável.

No backend, há uma função HelloWorld que, ao ser acessada pelo link do backend, retorna um texto para verificação do funcionamento do sistema.

* Frontend: Utilizamos React para o desenvolvimento do frontend, possibilitando uma experiência interativa e dinâmica para o usuário.

URLs dos Deploys

**Frontend:** https://final-project-poo2.vercel.app/

**Backend:** http://final-project-poo2.onrender.com/

**Rotas do Backend:**
 **Rotas da API**

| Rota                             | Função               | Descrição                                                       |
|----------------------------------|----------------------|-----------------------------------------------------------------|
| **HelloWorld**                   |                      |                                                                 |
| `/`                              | Hello World          | Exibe uma mensagem "Hello World".                               |
| **Admin**                        |                      |                                                                 |
| `/admin/login`                   | Login do Admin       | Autentica o admin com e-mail e senha.                           |
| `/admin/create`                  | Criar Admin          | Cria um novo admin.                                             |
| `/admin/{id}`                    | Exibir Admin         | Retorna as informações do admin pelo id.                        |
| `/admin/{id}`                    | Deletar Admin        | Remove o admin com o id especificado.                           |
| **Patient**                      |                      |                                                                 |
| `/patients/create`               | Criar Paciente       | Adiciona um novo paciente.                                      |
| `/patients/{cpf}`                | Exibir Paciente      | Retorna as informações do paciente pelo CPF.                    |
| `/patients/list`                 | Listar Pacientes     | Retorna todos os pacientes.                                     |
| `/patients/update/{cpf}`         | Atualizar Paciente   | Atualiza as informações do paciente com o CPF especificado.     |
| `/patients/delete/{cpf}`         | Deletar Paciente     | Remove o paciente com o CPF especificado.                       |
| **Doctor**                       |                      |                                                                 |
| `/doctor/create`                 | Criar Doutor         | Adiciona um novo médico.                                        |
| `/doctor/{crm}`                  | Atualizar Doutor     | Atualiza as informações do médico com o CRM especificado.       |
| `/doctor/{crm}`                  | Deletar Doutor       | Remove o médico com o CRM especificado.                         |
| `/doctor`                        | Listar Doutores      | Retorna todos os médicos.                                       |
| `/doctor/search?crm={crm}`       | Buscar por CRM       | Pesquisa médicos pelo CRM.                                      |
| `/doctor/search?name={name}`     | Buscar por Nome      | Pesquisa médicos pelo nome.                                     |
| `/doctor/search?specialty={specialty}` | Buscar por Especialidade | Pesquisa médicos pela especialidade.                  |
| **Consultation**                 |                      |                                                                 |
| `/consultations/create`          | Agendar Consulta     | Cria uma nova consulta.                                         |
| `/consultations/update`          | Atualizar Consulta   | Atualiza uma consulta com base nos dados fornecidos.            |
| `/consultations/{id}`            | Exibir Consulta      | Retorna as informações da consulta pelo id.                     |
| `/consultations/all`             | Listar Consultas     | Retorna todas as consultas.                                     |
| `/consultations/{id}`            | Cancelar Consulta    | Cancela a consulta com o id especificado.                       |
| `/consultations/patient-history/{cpf}` | Histórico do Paciente | Retorna o histórico de consultas de um paciente pelo CPF.|


**Modelagem do banco de dados**
Essa é a modelagem do banco de dados, foi escolhido PostgreSQL onde a tabela admin serve apenas para login e as tabelas Paciente, Médico e Consultas são conectadas porque para uma consulta é necessário um Paciente e um Médico e o Sistema faz essa verificação, onde só é possível cadastrar uma consulta com esse requisito, como podemos verificar nas próximas imagens do banco.

![Imagem do WhatsApp de 2024-11-10 à(s) 04 34 58_7a8f4ba6](https://github.com/user-attachments/assets/49c6635d-0c2f-48c0-84f3-d17e73d00f10)


**Persistência de dados:**

Admin:
![Imagem do WhatsApp de 2024-11-10 à(s) 04 33 42_3d18a29f](https://github.com/user-attachments/assets/51a848df-031e-480f-a825-179ffebd0e7d)

Consulta:
![Imagem do WhatsApp de 2024-11-10 à(s) 04 33 56_3e76eff5](https://github.com/user-attachments/assets/76aa57a6-f9a6-40a6-8b66-a861cdfa3944)

Doutor:
![Imagem do WhatsApp de 2024-11-10 à(s) 04 34 12_3f6d249d](https://github.com/user-attachments/assets/7152c47e-25e8-47a4-903a-2f3964b15a82)

Pacientes:
![Imagem do WhatsApp de 2024-11-10 à(s) 04 34 27_4510777e](https://github.com/user-attachments/assets/34d3ff64-ae0b-4060-85cd-305882d3209c)



**2. Padrões de Projeto Utilizados**
Padrões de projeto são implementações recorrentes de soluções que resolvem problemas comuns de desenvolvimento. No Sistema de Gestão de Consultas Médicas, os padrões foram aplicados para assegurar modularidade, reduzir acoplamento e garantir a fácil manutenção do código.

**Injeção de Dependências (@Autowired)**
Onde: Utilizado no AdminController, AdminService, e em outros pontos da aplicação onde dependências externas são necessárias.
Descrição: O padrão de Injeção de Dependências permite que as dependências necessárias sejam injetadas automaticamente pelo framework Spring, reduzindo o acoplamento entre as classes e melhorando a testabilidade. Com @Autowired, o Spring cria e injeta instâncias automaticamente, facilitando a modularidade e a substituição de implementações.

![image](https://github.com/user-attachments/assets/650e3e25-1d46-410b-a889-4f32f60a481d)

**Template Method (JpaTemplate)**
Onde: Aplicado no repositório AdminRepository e outros repositórios de entidades.
Descrição: O Template Method é utilizado no JpaTemplate para operações padrão de persistência de dados, como salvar, atualizar, e remover registros no banco de dados. Esse padrão permite que a estrutura básica do CRUD seja definida, enquanto os detalhes específicos podem ser modificados conforme necessário.

![image](https://github.com/user-attachments/assets/09776473-ccd6-4c1d-9157-7d6a1bd21651)

**Singleton**
Onde: Usado para gerenciar instâncias de Beans pelo Spring Framework.
Descrição: No contexto do Spring, o Singleton é um padrão implementado automaticamente para Beans, garantindo que apenas uma instância de cada Bean seja criada durante o ciclo de vida da aplicação. Isso otimiza o uso de recursos e facilita a gestão do estado compartilhado entre múltiplos componentes da aplicação.

![image](https://github.com/user-attachments/assets/d5d1f0f3-658b-4873-aa63-41bc8175924d)

**Factory Method - PatientFactory**
Onde: Implementado no PatientFactory.
Descrição: Este padrão permite encapsular a criação de objetos Patient, centralizando a lógica de criação e validação. Ao utilizar uma factory, a aplicação consegue criar objetos uniformemente, sem expor a lógica complexa de criação em diferentes pontos do código.

![image](https://github.com/user-attachments/assets/bd2bf784-d900-4213-b989-71a27aaafd98)

**Strategy para Buscas de Médicos**
Onde: Implementado no DoctorService.
Descrição: O padrão Strategy facilita a implementação de diferentes critérios de busca (por CRM, nome, especialidade), permitindo que o sistema adapte-se a novas necessidades de busca sem modificar o código principal. As diferentes estratégias são encapsuladas em classes distintas, promovendo a flexibilidade.

![image](https://github.com/user-attachments/assets/e83c99f2-ce55-46c2-be2f-16d9c416d5c9)

**Facade** para Centralização de Operações com Consultas
Onde: ConsultationFacade, usado no ConsultationController.
Descrição: O Facade simplifica a interação com várias operações relacionadas a consultas, como verificar a disponibilidade de médicos e agendar consultas. Ele oferece uma interface simplificada para o controle de consultas, centralizando a lógica de agendamento.

![image](https://github.com/user-attachments/assets/a522560b-e91d-4dee-90fb-f65ce2d473e2)

**Decorator** para Marcar Consultas como Urgentes
Onde: Implementado no UrgentConsultationDecorator.
Descrição: O Decorator permite que consultas sejam marcadas como urgentes sem alterar diretamente o objeto de consulta original, proporcionando maior flexibilidade na adição de comportamentos dinâmicos a objetos existentes.

![image](https://github.com/user-attachments/assets/09f3b9a7-b4f0-4222-a437-2bc8e4d1eab0)

**3. Princípios de Projeto**
Os princípios de design foram utilizados para melhorar a manutenibilidade e escalabilidade da aplicação, evitando problemas como alto acoplamento e falta de coesão.

Responsabilidade Única (SRP)
Onde Aplicado: PatientFactory e PatientValidator.
Descrição: O princípio de Responsabilidade Única promove uma organização em que cada classe tem uma única responsabilidade. No PatientFactory, a responsabilidade é criar pacientes; no PatientValidator, a responsabilidade é validar informações de pacientes.

![image](https://github.com/user-attachments/assets/860ecdbf-b17d-4278-aee6-33abaff72efa)

**Aberto/Fechado (OCP)**
Onde Aplicado: No DoctorService, com o uso do padrão Strategy.
Descrição: O princípio Aberto/Fechado permite que novas funcionalidades sejam adicionadas ao sistema sem modificar seu código original. No DoctorService, novas estratégias de busca podem ser adicionadas sem alterar o serviço principal.

![image](https://github.com/user-attachments/assets/a6d58933-7e54-41cb-82ac-59286e963ab8)

**Segregação de Interfaces (ISP)**
Onde Aplicado: Nas operações de histórico de consultas.
Descrição: A Segregação de Interfaces promove interfaces especializadas, evitando que uma interface obrigue as classes a implementarem métodos desnecessários. Nesse caso, o histórico de consultas é dividido entre ConsultationHistoryCreation e ConsultationHistoryQuery.

![image](https://github.com/user-attachments/assets/009450f5-105c-47ac-9fe5-b64c78707161)

**4. Tecnologias Utilizadas**
* Spring Boot
O Spring Boot foi escolhido como o framework principal pela sua robustez e facilidade na criação de aplicações em Java. Ele oferece suporte nativo para integração com banco de dados, além de ferramentas para controle de dependências e injeção de dependência.

Vantagens:

Facilita o desenvolvimento de APIs REST.
Possui uma ampla comunidade e suporte para diversos módulos (Spring Data, Security).
Configurações simplificadas para integração com bancos de dados.

**Desvantagens:**

Curva de aprendizado mais acentuada para iniciantes.
Pode ser pesado para aplicações muito simples.

![image](https://github.com/user-attachments/assets/2edfcd5c-ee93-41e0-b4e2-bd03f8b41248)

* PostgreSQL

O PostgreSQL foi escolhido como banco de dados relacional, atendendo aos requisitos de persistência e consulta eficientes. Ele oferece suporte a transações e é conhecido por sua confiabilidade.

**5. Conclusão**

Lições Aprendidas
O projeto do Sistema de Gestão de Consultas Médicas proporcionou uma visão prática dos padrões de design e princípios de arquitetura de software. Cada padrão e princípio utilizado contribuiu para uma aplicação modular e escalável, facilitando futuras expansões.

Dificuldades Encontradas
A implementação de alguns padrões, como o Decorator e o Facade, exigiu um maior entendimento do contexto e do funcionamento geral do Spring Boot. Além disso, a configuração inicial do Spring Boot para um ambiente com PostgreSQL apresentou desafios em termos de configuração e controle de dependências.

**6. Autores**
1. Leonardo Cardoso
2. Nathan Mota