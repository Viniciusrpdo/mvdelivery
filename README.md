# 🛵 MV.Delivery

### Sistema de gerenciamento de entregas

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-007396?style=for-the-badge)
![Swing](https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge)

## 📌 Sobre o projeto

O MV.Delivery é um sistema desktop desenvolvido para auxiliar no gerenciamento de operações de entrega, centralizando informações sobre clientes, entregadores e pedidos.

O projeto foi desenvolvido durante o curso técnico de Desenvolvimento de Sistemas do SENAC, aplicando conceitos de programação orientada a objetos, banco de dados relacional e desenvolvimento de interfaces gráficas.

## 🚀 Funcionalidades

- Cadastro de clientes.
- Cadastro de entregadores.
- Gerenciamento de pedidos.
- Atualização do status das entregas.
- Histórico de status dos pedidos.
- Registro de feedback.
- Modo de demonstração em memória.
- Integração com banco de dados MySQL via JDBC.

## 🛠️ Tecnologias utilizadas

- Java
- Java Swing
- JDBC
- MySQL
- SQL
- Apache Ant
- NetBeans
- Git e GitHub

## 🏗️ Arquitetura do sistema

O projeto está organizado em camadas, separando as responsabilidades da aplicação.

- **Model:** entidades do sistema.
- **Repository:** persistência de dados, interfaces e regras.
- **App:** interface gráfica e execução da aplicação.

A implementação JDBC utiliza PreparedStatement e transações para operações envolvendo pedidos e histórico.

## 📂 Estrutura do projeto

```text
MVDelivery/
├── docs/
├── lib/
├── nbproject/
├── sql/
├── src/
│   └── br/com/mvdelivery/
│       ├── model/
│       ├── repository/
│       └── app/
├── config.example.properties
├── build.xml
├── TESTES.txt
└── README.md
```

## ⚙️ Requisitos

- JDK 8 ou superior
- Apache NetBeans ou Apache Ant
- MySQL Server
- MySQL Connector/J compatível

## 📥 Instalação

1. Clone o repositório:

```bash
git clone https://github.com/Viniciusrpdo/mvdelivery.git
```

2. Execute os scripts do banco de dados, nesta ordem, em um banco vazio:

- `sql/mv_delivery.sql`
- `sql/dados_exemplo.sql`

Os scripts foram reconstruídos a partir da documentação do projeto. Compare-os com os originais antes de utilizar dados existentes.

3. Baixe o MySQL Connector/J e coloque o arquivo JAR na pasta `lib/`.

4. Copie o arquivo `config.example.properties` para `config.properties` e configure suas credenciais locais.

5. Abra o projeto no NetBeans como projeto Ant freeform e execute a aplicação.

Alternativamente:

```bash
ant run
```

## 🧪 Modo de demonstração

É possível executar o sistema sem conexão com o banco de dados após a compilação:

```bash
java -cp build/classes br.com.mvdelivery.app.MVDeliveryApp --memoria
```

## 🔒 Segurança

- Utilização de PreparedStatement.
- Controle de transações no banco de dados.
- Separação das configurações locais.
- Não publique credenciais de acesso ao banco.

## 📊 Status do projeto

- [x] Estrutura da aplicação
- [x] Interface gráfica
- [x] Compilação
- [x] Testes em memória
- [ ] Validação da conexão real com MySQL
- [ ] Validação da persistência no banco
- [ ] Validação da execução no NetBeans
- [ ] Autenticação de produção

## 🔮 Melhorias futuras

- Implementação de autenticação de usuários.
- Aprimoramento da interface gráfica.
- Desenvolvimento de uma API REST.
- Evolução para Spring Boot.
- Implementação de testes automatizados.

## 👨‍💻 Desenvolvedor

**Marcos Vinícius Rodrigues Pereira de Oliveira**

Desenvolvedor Back-end Java em formação.

[GitHub](https://github.com/Viniciusrpdo)

---

💡 Projeto desenvolvido com foco em aprendizado, evolução profissional e aplicação prática de conhecimentos em desenvolvimento de software.
