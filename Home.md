**Sistema de Gestão de Consultas Médicas**


* 1. Introdução (Home)
O Sistema de Gestão de Consultas Médicas é uma aplicação web desenvolvida para auxiliar clínicas e consultórios médicos na organização e no gerenciamento de suas consultas. A plataforma permite o cadastro de pacientes, médicos e consultas, fornecendo uma interface fácil de usar para gerenciar informações essenciais para o funcionamento eficiente de um ambiente médico.

Para reforçar a identidade do projeto, recomenda-se a criação de uma logo personalizada, que poderá ser inserida nesta seção para enriquecer a experiência de navegação e consulta.

* Explicação das Opções Laterais
Dashboard: A tela principal do sistema, exibindo um resumo geral, incluindo o total de consultas, pacientes e médicos. Aqui, os usuários podem visualizar rapidamente informações relevantes sobre o estado atual do sistema.

Cadastro: Área destinada ao cadastro de novos usuários, administradores ou profissionais de saúde no sistema. Esta seção permite criar contas com diferentes permissões e funções dentro da plataforma.

Pacientes: Permite visualizar, adicionar e gerenciar informações de pacientes. Inclui o histórico de consultas e dados de contato, facilitando o acompanhamento dos pacientes cadastrados no sistema.

Médicos: Similar à seção de pacientes, esta área permite gerenciar o cadastro de médicos, visualizando especialidades, horários de atendimento e outros detalhes importantes.

Consultas: A seção de consultas possibilita o agendamento e gerenciamento de consultas. Aqui, é possível criar novas consultas, verificar consultas já agendadas e possivelmente visualizar informações sobre consultas passadas.

Exportar Dados: Permite exportar dados do sistema, como registros de pacientes, médicos e consultas, em formatos compatíveis com outras ferramentas de análise ou backup, como Excel ou PDF.

Configurações: Na seção de configurações, o usuário pode personalizar e ajustar as preferências do sistema, como configurações de notificações, dados de perfil e opções de personalização da interface.

Logout: Encerra a sessão do usuário, levando-o de volta à tela de login, garantindo a segurança dos dados, especialmente em dispositivos compartilhados.

Essas opções laterais permitem uma navegação intuitiva e completa, facilitando o gerenciamento das informações de saúde no sistema Med Agenda.

* Visualização das Opções Laterais
Abaixo estão imagens que ilustram cada uma das principais opções laterais do sistema Med Agenda. Essas capturas de tela fornecem uma visão detalhada das interfaces, permitindo que o usuário compreenda melhor o layout e a funcionalidade de cada seção.

Dashboard
O Dashboard oferece uma visão geral do sistema, incluindo o número total de consultas, pacientes e médicos. É a tela principal e inicial do sistema.


Cadastro
A área de cadastro permite a criação de novos registros de usuários, médicos e administradores. Essa seção é usada para gerenciar as contas e permissões.


Pacientes
Na seção de pacientes, é possível visualizar a lista de todos os pacientes cadastrados, além de gerenciar informações como histórico médico e detalhes pessoais.


Médicos
A seção de médicos permite gerenciar os registros de profissionais de saúde, incluindo suas especialidades, horários de atendimento e outras informações importantes.


Consultas
Nesta seção, é possível criar, visualizar e gerenciar consultas médicas. O usuário pode agendar novas consultas, conferir detalhes e editar informações conforme necessário.


Exportar Dados
A opção de exportação de dados permite ao usuário baixar informações em formatos comuns, como Excel ou PDF, para análise ou backup de registros do sistema.


Configurações
A seção de configurações permite ajustes personalizados, incluindo configurações de notificação, dados de perfil e preferências do sistema.


Logout
A opção de logout finaliza a sessão do usuário, levando-o de volta para a tela de login e garantindo a segurança dos dados ao encerrar a sessão ativa.


**2. Padrões de Projeto Utilizados**
Padrões de projeto são implementações recorrentes de soluções que resolvem problemas comuns de desenvolvimento. No Sistema de Gestão de Consultas Médicas, os padrões foram aplicados para assegurar modularidade, reduzir acoplamento e garantir a fácil manutenção do código.

**Injeção de Dependências (@Autowired)**
Onde: Utilizado no AdminController, AdminService, e em outros pontos da aplicação onde dependências externas são necessárias.
Descrição: O padrão de Injeção de Dependências permite que as dependências necessárias sejam injetadas automaticamente pelo framework Spring, reduzindo o acoplamento entre as classes e melhorando a testabilidade. Com @Autowired, o Spring cria e injeta instâncias automaticamente, facilitando a modularidade e a substituição de implementações.
Exemplo:
@RestController
public class AdminController {
    
    @Autowired
    private AdminService adminService;

    // Outros métodos
}

**Template Method (JpaTemplate)**
Onde: Aplicado no repositório AdminRepository e outros repositórios de entidades.
Descrição: O Template Method é utilizado no JpaTemplate para operações padrão de persistência de dados, como salvar, atualizar, e remover registros no banco de dados. Esse padrão permite que a estrutura básica do CRUD seja definida, enquanto os detalhes específicos podem ser modificados conforme necessário.
Exemplo:
public interface AdminRepository extends JpaRepository<Admin, Long> {
    // JpaTemplate fornece métodos padrão para operações CRUD
}
**Singleton**
Onde: Usado para gerenciar instâncias de Beans pelo Spring Framework.
Descrição: No contexto do Spring, o Singleton é um padrão implementado automaticamente para Beans, garantindo que apenas uma instância de cada Bean seja criada durante o ciclo de vida da aplicação. Isso otimiza o uso de recursos e facilita a gestão do estado compartilhado entre múltiplos componentes da aplicação.
Exemplo:


@Component
public class ApplicationConfig {
    // Instância única gerenciada pelo Spring
}

**Factory Method - PatientFactory**
Onde: Implementado no PatientFactory.
Descrição: Este padrão permite encapsular a criação de objetos Patient, centralizando a lógica de criação e validação. Ao utilizar uma factory, a aplicação consegue criar objetos uniformemente, sem expor a lógica complexa de criação em diferentes pontos do código.
Exemplo:

public class PatientFactory {
    public static Patient createPatient(String name, String cpf) {
        // Validação e criação de um novo paciente
        return new Patient(name, cpf);
    }
}

**Strategy para Buscas de Médicos**
Onde: Implementado no DoctorService.
Descrição: O padrão Strategy facilita a implementação de diferentes critérios de busca (por CRM, nome, especialidade), permitindo que o sistema adapte-se a novas necessidades de busca sem modificar o código principal. As diferentes estratégias são encapsuladas em classes distintas, promovendo a flexibilidade.
Exemplo:

public interface DoctorSearchStrategy {
    List<Doctor> search(String query);
}

public class SearchDoctorByName implements DoctorSearchStrategy {
    // Implementação da busca por nome
}


**Facade** para Centralização de Operações com Consultas
Onde: ConsultationFacade, usado no ConsultationController.
Descrição: O Facade simplifica a interação com várias operações relacionadas a consultas, como verificar a disponibilidade de médicos e agendar consultas. Ele oferece uma interface simplificada para o controle de consultas, centralizando a lógica de agendamento.
Exemplo:

public class ConsultationFacade {
    public boolean scheduleConsultation(Patient patient, Doctor doctor, LocalDateTime date) {
        // Lógica de agendamento e verificação de disponibilidade
    }
}

**Decorator** para Marcar Consultas como Urgentes
Onde: Implementado no UrgentConsultationDecorator.
Descrição: O Decorator permite que consultas sejam marcadas como urgentes sem alterar diretamente o objeto de consulta original, proporcionando maior flexibilidade na adição de comportamentos dinâmicos a objetos existentes.
Exemplo:


public class UrgentConsultationDecorator extends Consultation {
    private Consultation consultation;

    public UrgentConsultationDecorator(Consultation consultation) {
        this.consultation = consultation;
    }

    // Método para indicar consulta urgente
}

**3. Princípios de Projeto**
Os princípios de design foram utilizados para melhorar a manutenibilidade e escalabilidade da aplicação, evitando problemas como alto acoplamento e falta de coesão.

Responsabilidade Única (SRP)
Onde Aplicado: PatientFactory e PatientValidator.
Descrição: O princípio de Responsabilidade Única promove uma organização em que cada classe tem uma única responsabilidade. No PatientFactory, a responsabilidade é criar pacientes; no PatientValidator, a responsabilidade é validar informações de pacientes.
Exemplo:


public class PatientFactory {
    // Responsável apenas pela criação de instâncias de pacientes
}
**Aberto/Fechado (OCP)**
Onde Aplicado: No DoctorService, com o uso do padrão Strategy.
Descrição: O princípio Aberto/Fechado permite que novas funcionalidades sejam adicionadas ao sistema sem modificar seu código original. No DoctorService, novas estratégias de busca podem ser adicionadas sem alterar o serviço principal.
Exemplo:


public class DoctorService {
    private DoctorSearchStrategy searchStrategy;

    public void setSearchStrategy(DoctorSearchStrategy strategy) {
        this.searchStrategy = strategy;
    }
}
**Segregação de Interfaces (ISP)**
Onde Aplicado: Nas operações de histórico de consultas.
Descrição: A Segregação de Interfaces promove interfaces especializadas, evitando que uma interface obrigue as classes a implementarem métodos desnecessários. Nesse caso, o histórico de consultas é dividido entre ConsultationHistoryCreation e ConsultationHistoryQuery.
Exemplo:


public interface ConsultationHistoryCreation {
    void addConsultation(Consultation consultation);
}

public interface ConsultationHistoryQuery {
    List<Consultation> getHistory(Patient patient);
}

**4. Tecnologias Utilizadas**
* Spring Boot
O Spring Boot foi escolhido como o framework principal pela sua robustez e facilidade na criação de aplicações em Java. Ele oferece suporte nativo para integração com banco de dados, além de ferramentas para controle de dependências e injeção de dependência.

Vantagens:

Facilita o desenvolvimento de APIs REST.
Possui uma ampla comunidade e suporte para diversos módulos (Spring Data, Security).
Configurações simplificadas para integração com bancos de dados.
Desvantagens:

Curva de aprendizado mais acentuada para iniciantes.
Pode ser pesado para aplicações muito simples.
Exemplo de Código com Spring Boot:


@SpringBootApplication
public class MedicalConsultationManagementApplication {
    public static void main(String[] args) {
        SpringApplication.run(MedicalConsultationManagementApplication.class, args);
    }
}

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