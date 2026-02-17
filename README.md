# 🎬 Projeto Streaming - Banco de Dados em Grafos (Neo4j)

Este repositório contém o banco de dados **Streaming**, modelado em **Neo4j** utilizando conceitos de grafos para representar usuários, filmes, séries, gêneros, atores e diretores.  
O objetivo é demonstrar como bancos orientados a grafos permitem consultas poderosas, especialmente para sistemas de recomendação.

---

## 📦 Arquivos do Repositório

- **streaming.dump** → Backup completo do banco de dados Neo4j  
- **README.md** → Documentação do projeto  
- *(Opcional)* `streaming.cypher` → Script de criação (caso você adicione depois)

---

## 🚀 Como importar o arquivo `.dump` no Neo4j Desktop

Siga os passos abaixo para restaurar o banco:

1. Abra o **Neo4j Desktop**  
2. Crie um novo banco de dados (pode ser vazio)  
3. Clique nos **três pontinhos** ao lado do banco  
4. Selecione **"Restore from dump"**  
5. Escolha o arquivo **streaming.dump** deste repositório  
6. Inicie o banco normalmente

Pronto! Seu banco estará restaurado com todos os nós e relacionamentos.

---

## 🧱 Estrutura do Grafo

### 🟦 **Nós (Entidades)**

- **User** → Usuários da plataforma  
- **Movie** → Filmes  
- **Series** → Séries  
- **Genre** → Gêneros  
- **Actor** → Atores  
- **Director** → Diretores  

### 🔗 **Relacionamentos**

- `(:User)-[:WATCHED {rating}]->(:Movie|:Series)`  
- `(:Movie|:Series)-[:IN_GENRE]->(:Genre)`  
- `(:Actor)-[:ACTED_IN]->(:Movie|:Series)`  
- `(:Director)-[:DIRECTED]->(:Movie|:Series)`  

---

## 📊 Consultas de Exemplo (Cypher)

### 🎥 1. Filmes assistidos por Alice
```cypher
MATCH (u:User {name:"Alice"})-[:WATCHED]->(m:Movie)
RETURN m.title AS Filme;

## 👨‍💻 Autor

**Joaci Queiroz** Projeto desenvolvido como parte do desafio da Digital Innovation One (DIO). Sinta-se à vontade para contribuir, sugerir melhorias ou abrir issues.

- GitHub: https://github.com/JoaciQueiroz  
- LinkedIn: https://linkedin.com/in/joaci-queiroz  
- E-mail: queiroz.joacic@gmail.com

