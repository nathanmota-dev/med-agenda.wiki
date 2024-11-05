
# Med Agenda

## Introdução (Home)

### Descrição do Sistema
O **Med Agenda** é um sistema desenvolvido para o gerenciamento de consultas médicas, oferecendo funcionalidades para cadastrar pacientes e médicos, agendar consultas e gerenciar o histórico de atendimentos. Com uma interface amigável e intuitiva, ele facilita o controle de agendamentos para clínicas e consultórios, permitindo que administradores e usuários mantenham uma agenda organizada e eficiente.

### Motivação
O desenvolvimento do Med Agenda foi motivado pela necessidade de otimizar o processo de agendamento em ambientes médicos, onde o gerenciamento de consultas pode ser complexo e suscetível a erros. Escolhemos desenvolver este software para oferecer uma solução prática e confiável, além de aplicar conhecimentos de padrões e princípios de projeto, adquirindo experiência em práticas essenciais para a construção de sistemas robustos.

![image](https://github.com/user-attachments/assets/20c54edf-9869-486c-b16f-4d1de1d3dd1c)
 **Logo do sistema**

![Imagem do WhatsApp de 2024-10-29 à(s) 09 27 47_04062293](https://github.com/user-attachments/assets/74ff0683-dc7d-408c-9d59-82644415455f)
 **Imagem da tela Inicial do sistema**

![Imagem do WhatsApp de 2024-10-29 à(s) 09 30 28_e2c0d7fa](https://github.com/user-attachments/assets/a09aa5b7-8f15-48b5-8b9d-a5ae377222d1)
 ** Tela de Login.**

![Imagem do WhatsApp de 2024-10-27 à(s) 17 14 16_0d6cb28c](https://github.com/user-attachments/assets/5bcae7c4-f7f7-4234-8c3c-7ad2c8632b96)
 ** Dashboard de gestão de médicos.**

### Funcionalidades Principais
- **Autenticação de Administradores**
- **Gerenciamento de Pacientes e Médicos**
- **Agendamento e Histórico de Consultas**

---

## Padrões de Projeto

O desenvolvimento do Med Agenda utilizou diversos padrões de projeto para tornar o código mais organizado e flexível, garantindo que o sistema seja sustentável e de fácil manutenção.

### 1. Singleton
O padrão Singleton foi utilizado para garantir que certas classes, como as de configuração de banco de dados, tenham apenas uma única instância em toda a aplicação, evitando duplicação de recursos.

**Exemplo de Código**:
```java
public class DatabaseConnection {
    private static DatabaseConnection instance;

    private DatabaseConnection() {
        // Configuração de conexão com o banco de dados
    }

    public static synchronized DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}
```

### 2. Strategy
Implementamos o padrão Strategy para permitir diferentes estratégias de busca de médicos, como por CRM, especialidade ou nome, mantendo a flexibilidade para adicionar novas estratégias no futuro.

**Exemplo de Código**:
```java
public interface DoctorSearchStrategy {
    List<Doctor> search(String criteria);
}

public class SearchDoctorByName implements DoctorSearchStrategy {
    public List<Doctor> search(String name) {
        // Implementação da busca por nome
    }
}

public class SearchDoctorBySpecialty implements DoctorSearchStrategy {
    public List<Doctor> search(String specialty) {
        // Implementação da busca por especialidade
    }
}
```

### 3. Factory Method
Utilizamos o Factory Method para a criação de objetos, especialmente no cadastro de pacientes, onde são aplicadas validações específicas antes de instanciar um novo objeto.

**Exemplo de Código**:
```java
public class PatientFactory {
    public static Patient createPatient(String cpf, String name) {
        // Validação de CPF e criação do paciente
        return new Patient(cpf, name);
    }
}
```

---

## Princípios de Projeto

Para garantir a qualidade e a manutenibilidade do código, adotamos diversos princípios de projeto.

### 1. Princípio de Responsabilidade Única (SRP)
Cada classe no sistema possui uma única responsabilidade, o que facilita a manutenção e reduz o acoplamento entre as partes do código.

**Exemplo de Código**:
```java
public class PatientValidator {
    public boolean isValid(Patient patient) {
        // Lógica de validação do paciente
    }
}
```

### 2. Princípio Aberto/Fechado (OCP)
As classes foram implementadas de forma a permitir a extensão de funcionalidades sem a necessidade de modificar o código existente, especialmente na busca de médicos.

**Exemplo de Código**:
```java
public class DoctorSearchService {
    private DoctorSearchStrategy strategy;

    public DoctorSearchService(DoctorSearchStrategy strategy) {
        this.strategy = strategy;
    }

    public List<Doctor> search(String criteria) {
        return strategy.search(criteria);
    }
}
```

### 3. Princípio da Inversão de Dependência (DIP)
Dependemos de abstrações ao invés de implementações, o que facilita a troca de dependências e a injeção de dependência, especialmente para repositórios e serviços.

**Exemplo de Código**:
```java
public class ConsultationService {
    private final DoctorRepository doctorRepository;

    public ConsultationService(DoctorRepository doctorRepository) {
        this.doctorRepository = doctorRepository;
    }
}
```

---

## Framework

### Framework Utilizado: Spring Boot
Optamos por utilizar o **Spring Boot** como framework principal devido à sua facilidade de configuração, integração com bancos de dados, e suporte à injeção de dependências. O Spring Boot também oferece uma excelente estrutura para desenvolvimento de APIs RESTful, permitindo a construção de um backend robusto para o Med Agenda.

### Vantagens e Desvantagens
- **Vantagens**: O Spring Boot simplifica a configuração do projeto e oferece escalabilidade, além de contar com uma comunidade ativa.
- **Desvantagens**: Pode ser um pouco complexo para projetos muito pequenos, aumentando o tempo de inicialização do sistema.

**Exemplo de Código com Spring Boot**:
```java
@RestController
@RequestMapping("/patients")
public class PatientController {

    private final PatientService patientService;

    public PatientController(PatientService patientService) {
        this.patientService = patientService;
    }

    @PostMapping("/create")
    public ResponseEntity<Patient> createPatient(@RequestBody Patient patient) {
        return ResponseEntity.ok(patientService.createPatient(patient));
    }
}
```

---

## Conclusão

### Lições Aprendidas
Com o desenvolvimento do Med Agenda, aprendemos a importância de aplicar padrões e princípios de projeto para tornar o código mais organizado e flexível. A experiência com o Spring Boot foi enriquecedora, pois nos permitiu explorar um framework moderno e aprender a configurá-lo e integrá-lo com um banco de dados relacional. Além disso, aprendemos a importância do design orientado a princípios e padrões de projeto.

### Dificuldades Encontradas
As principais dificuldades incluíram a configuração do banco de dados PostgreSQL no Neon.tech e a implementação de certos padrões, como o Strategy, de forma eficiente e adaptada ao nosso sistema. Além disso, a familiarização com o Spring Boot e a resolução de erros de configuração também representaram um desafio inicial.

---

## Autores

- **Nathan Mota**
- **Leonardo Cardoso**

Este projeto foi desenvolvido como parte do trabalho final da disciplina de Programação Orientada a Objetos 2, e ambos os autores contribuíram na implementação e documentação do Med Agenda.

