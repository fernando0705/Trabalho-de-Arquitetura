# Agendamento de Consultas

API REST para agendamento de consultas médicas, desenvolvida como trabalho da disciplina de Arquitetura de Software, aplicando os princípios da Clean Architecture.

## Integrantes

- João Victor Ferro
- João Pedro Raizer
- Fernando Ancioto
- Sibelly Vitória
- Pietro Filla
- Gabriel Patriota

**Instituição:** UniFil — Centro Universitário Filadélfia
**Curso:** Ciência da Computação
**Disciplina:** Arquitetura de Software: Estilos arquiteturais
**Professor:** Leonardo Correa de Souza

## Sobre o projeto

O sistema permite que um paciente agende, consulte e cancele consultas com médicos previamente cadastrados. A API expõe endpoints REST para médicos, pacientes e consultas, e inclui uma interface web simples para uso do paciente.

O foco do trabalho está na organização do código em camadas e no isolamento do domínio em relação aos detalhes de infraestrutura.

## Escopo

**Dentro do escopo:**

- Modelagem do domínio de agendamento de consultas
- Separação em camadas segundo a Clean Architecture
- Padrão Gateway para isolar o domínio da persistência
- Agendamento, consulta e cancelamento de consultas
- Interface web para o paciente

**Fora do escopo:**

- Autenticação e autorização de usuários
- Cadastro de pacientes e médicos pela interface
- Controle de perfis e permissões

O sistema pressupõe que pacientes e médicos já estão cadastrados na clínica. O cadastro é feito no atendimento presencial, fora do escopo deste trabalho. Os dados iniciais são populados automaticamente pelo `DataSeeder`.

## Arquitetura

O projeto segue a Clean Architecture, com dependências apontando sempre para dentro:

```text
presentation  →  application  →  domain
                      ↑
               infrastructure
```

**domain** — entidades e regras de negócio. Não conhece Spring, banco de dados nem HTTP.

**application** — casos de uso e interfaces de gateway. Orquestra o domínio sem conhecer detalhes de persistência.

**infrastructure** — implementações concretas: repositórios JPA, gateways, configuração e seeder.

**presentation** — controllers REST e a interface web estática.

O padrão Gateway garante que o domínio dependa apenas de interfaces, nunca de implementações de banco.

## Tecnologias

- Java 25
- Spring Boot 4.1.3
- Spring Data JPA
- Spring Validation
- H2 Database (em memória)
- Maven

## Como executar

Pré-requisitos: Java 25 e Maven instalados.

```bash
git clone [URL do repositório]
cd agendamento-consultas
./mvnw spring-boot:run
```

No Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

A aplicação sobe em `http://localhost:8080`.

**Interface web:** `http://localhost:8080/`

**H2 Console:** `http://localhost:8080/h2-console`

```text
JDBC URL: jdbc:h2:mem:agendadb
User Name: sa
Password: (vazio)
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/medicos` | Lista todos os médicos |
| GET | `/api/pacientes` | Lista todos os pacientes |
| POST | `/api/consultas` | Agenda uma nova consulta |
| GET | `/api/consultas/agenda?data=AAAA-MM-DD` | Lista as consultas de uma data |
| DELETE | `/api/consultas/{id}` | Cancela uma consulta |

### Exemplo de agendamento

```json
POST /api/consultas
{
  "pacienteId": "33333333-3333-3333-3333-333333333333",
  "medicoId": "11111111-1111-1111-1111-111111111111",
  "inicio": "2026-11-25T09:00:00",
  "fim": "2026-11-25T09:30:00"
}
```

## Dados de teste

O `DataSeeder` popula automaticamente 5 médicos e 10 pacientes a cada inicialização, já que o banco H2 é em memória com `create-drop`.

**Médicos:**

| Nome | Especialidade | CRM |
|---|---|---|
| Dr. Carlos Silva | Cardiologia | CRM-12345 |
| Dra. Ana Souza | Dermatologia | CRM-67890 |
| Dr. Rafael Lima | Ortopedia | CRM-34567 |
| Dra. Juliana Alves | Pediatria | CRM-45678 |
| Dr. Marcos Pereira | Clínica Geral | CRM-56789 |

**Pacientes para login na interface:**

| Nome | CPF |
|---|---|
| João Victor Ferro | 123.456.789-00 |
| Maria Santos | 987.654.321-00 |
| Pedro Henrique Costa | 111.222.333-44 |
| Beatriz Oliveira | 222.333.444-55 |
| Lucas Martins | 333.444.555-66 |
| Camila Rocha | 444.555.666-77 |
| Thiago Nunes | 555.666.777-88 |
| Fernanda Dias | 666.777.888-99 |
| Bruno Carvalho | 777.888.999-00 |
| Larissa Mendes | 888.999.000-11 |

## Estrutura de diretórios

```text
src/main/java/br/unifil/agendamento/
├── domain/
│   ├── entities/
│   └── gateways/
├── application/
│   ├── usecases/
│   └── dtos/
├── infrastructure/
│   ├── config/
│   │   └── DataSeeder.java
│   └── persistence/
│       ├── entities/
│       ├── repositories/
│       └── gateways/
└── presentation/
    └── controllers/

src/main/resources/
├── static/
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
└── application.yml
```

## Decisões de projeto

**Clean Architecture** — o domínio não conhece Spring nem JPA. As entidades de domínio são independentes das entidades JPA, e a conversão acontece na camada de infraestrutura.

**Padrão Gateway** — os casos de uso dependem de interfaces (`MedicoGateway`, `PacienteGateway`, `ConsultaGateway`), nunca de repositórios Spring Data. Isso permite trocar o banco sem alterar o domínio.

**Banco em memória** — o H2 em memória com `create-drop` mantém o projeto simples de executar, sem exigir instalação de banco. Os dados são recriados a cada inicialização pelo seeder.
