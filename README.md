# Ferrovia Estação Java

Sistema web de gerenciamento de rotas ferroviárias em **Java (JSP + Servlet) com MySQL**, para cadastrar, consultar, atualizar e excluir rotas de trens com origem, destino, carga e trem responsável. Projeto da disciplina Implementação Orientada a Objetos (IOO), 3º semestre de Engenharia de Software (UMC), avaliação M2.

## Funcionalidades

### Já implementado

- **Cadastrar rota**: formulário com trem responsável, carga, origem e destino; após cadastrar, exibe a página de sucesso (ou de erro, se algo falhar).
- **Consultar rota por ID**: busca a rota pelo ID e exibe seus dados em uma página só de leitura.
- **Consulta geral**: lista todas as rotas cadastradas em uma tabela.
- **Atualizar rota**: consulta a rota pelo ID, edita trem responsável, carga, origem e destino e efetiva a atualização.
- **Deletar rota**: exclui a rota pelo ID e exibe a lista atualizada.
- **Páginas de sucesso e erro**: retorno visual para cada operação.
- **Persistência em MySQL com DAO**: os dados são gravados e lidos do banco `dbFerroviaria` (tabela `rotaFerrovia`) com `PreparedStatement`, protegendo contra SQL Injection.

### Planejado

- **Salvar os demais atributos da rota**: o modelo `Rota` tem 10 atributos (distância, duração estimada, horários de partida e chegada e status), mas o formulário e o DAO trabalham hoje com trem responsável, carga, origem e destino.

## Tecnologias utilizadas

- **Java 23**
- **JSP e Servlets** (`javax.servlet`) para as páginas e o controlador
- **JDBC** com **MySQL Connector/J 9.5.0** para o acesso ao banco
- **MySQL** — banco `dbFerroviaria`, tabela `rotaFerrovia`
- **HTML, CSS e JavaScript** para as páginas
- **NetBeans (Ant)** e **Apache Tomcat 9** como servidor de aplicação
- Padrões **MVC** (Model `Rota`, View JSP, Controller `control_rota`) e **DAO** (`rotaDAO`)

## Estrutura do projeto

```text
ferrovia-estacao-java/
├── dbFerroviaria.sql              # cria o banco dbFerroviaria e a tabela rotaFerrovia
├── mysql-connector-j-9.5.0.jar    # driver JDBC do MySQL (2,6 MB)
├── cores do projeto.pdf           # paleta de cores do projeto
├── ferroviaria/                   # projeto web NetBeans (Ant)
│   ├── src/java/
│   │   ├── controller/control_rota.java  # servlet: CADASTRAR, DELETAR, CONSULTAR BY ID,
│   │   │                                 # CONSULTAR TODOS, ATUALIZAR e EFETIVAR ATUALIZAÇÃO
│   │   ├── DAO/rotaDAO.java              # cadastrar, deletar, atualizar, consultarById, consultarTodos
│   │   ├── model/Rota.java               # entidade Rota, com 10 atributos
│   │   └── util/dbConnection.java        # conexão JDBC com o MySQL
│   ├── web/
│   │   ├── index.html             # página inicial (formulário e botões das operações)
│   │   ├── adicionar.jsp          # formulário de cadastro de rota
│   │   ├── atualizarDados.jsp     # formulário de atualização de rota
│   │   ├── consultaID.jsp         # exibe a rota consultada por ID
│   │   ├── consultaGeral.jsp      # lista todas as rotas cadastradas
│   │   ├── listarAtributos.jsp    # lista as rotas após a exclusão
│   │   ├── erro.jsp               # página de erro
│   │   ├── sucesso.jsp            # página de sucesso
│   │   ├── *.css / *.js           # estilos e scripts das páginas
│   │   └── META-INF/context.xml   # contexto da aplicação (/ferroviaria)
│   ├── build.xml
│   └── nbproject/
└── README.md
```

## Pré-requisitos

- **JDK 23**
- **NetBeans** com **Apache Tomcat 9** configurado
- **MySQL** instalado e em execução

## Como executar

```bash
# Clone o repositório
git clone https://github.com/beatrizjoliveira/ferrovia-estacao-java.git

# Acesse a pasta do projeto
cd ferrovia-estacao-java

# Crie o banco de dados e a tabela de rotas (ajuste usuário e senha do seu MySQL)
mysql -u root -p < dbFerroviaria.sql
```

Depois:

1. Se o seu MySQL não usa usuário `root` e senha `admin`, ajuste em `ferroviaria/src/java/util/dbConnection.java`.
2. Abra o projeto `ferroviaria` no NetBeans e execute (Run) — o NetBeans compila, gera o `ferroviaria.war` e publica no Tomcat.
3. Acesse `http://localhost:8080/ferroviaria`.

## Modelo de dados

| Tabela | Colunas |
|---|---|
| `rotaFerrovia` | `id` (auto-incremento, chave primária), `origem`, `destino`, `distancia`, `duracao_estimativa`, `carga`, `horario_partida`, `horario_chegada`, `trem_responsavel`, `status` |

Exemplo já cadastrado no script: São Paulo → Campinas, 96,5 km, 01h20, carga de grãos, partida 08:20 e chegada 09:20, trem da MRS Logística.

## Autor

Desenvolvido por **Beatriz Oliveira** — [beatrizjoliveira](https://github.com/beatrizjoliveira)
