Diagrama de classes e respectivo dicionário de dados:

| Campo       | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                                      |
|-------------|--------------|------|----------------|-------------------|------------------------------------------------|
| Id          | GUID         | Não  | Sim (Exclusivo)| Não               | Identificador único do livro de endereços.     |
| UserName    | String       | Não  | Não            | Não               | Nome de usuário associado ao livro de endereços. |
| Contacts    | List<Contact>| Não  | Não            | Não               | Lista de contatos associados ao livro de endereços. Cada contato é representado por um objeto da classe `Contact`. |
