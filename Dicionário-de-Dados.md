
# AddressBook
| Campo       | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                                      |
|-------------|--------------|------|----------------|-------------------|------------------------------------------------|
| Id          | GUID         | Não  | Sim (Exclusivo)| Não               | Identificador único do livro de endereços.     |
| UserName    | String       | Não  | Não            | Não               | Nome de usuário associado ao livro de endereços. |
| Contacts    | List<Contact>| Não  | Não            | Não               | Lista de contatos associados ao livro de endereços. Cada contato é representado por um objeto da classe `Contact`. |

# Entity

| Campo      | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                            |
|------------|--------------|------|----------------|-------------------|--------------------------------------|
| Id         | GUID         | No   | Sim            | Não               | Identificador único da entidade      |



# contact:

| Campo       | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                                      |
|-------------|--------------|------|----------------|-------------------|------------------------------------------------|
| Id          | GUID         | Não  | Sim (Exclusivo)| Não               | Identificador único do contato.               |
| Name        | String       | Não  | Não            | Não               | Nome do contato.                              |
| Phones      | List<Phone>  | Não  | Não            | Não               | Lista de telefones associados ao contato. Cada telefone é representado por um objeto da classe `Phone`. |

# Phone

| Campo  | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                                      |
|--------|--------------|------|----------------|-------------------|------------------------------------------------|
| Number | String       | Não  | Não            | Não               | Número de telefone.                           |
| Type   | PhoneType    | Não  | Não            | Não               | Tipo de telefone, conforme enumerado pela enumeração `PhoneType`. |


# Enum PhoneType
| Valor  | Descrição                              |
|--------|----------------------------------------|
| Home   | Telefone residencial                    |
| Work   | Telefone do trabalho                    |
| Mobile | Telefone móvel                          |
| Other  | Outro tipo de telefone                  |

# User

| Campo      | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                            |
|------------|--------------|------|----------------|-------------------|--------------------------------------|
| Id         | GUID         | No   | Sim            | Não               | Identificador único da entidade      |
| Name       | VARCHAR      | Não  | Não            | Não               | Nome do usuário                      |
| Pasword    | VARCHAR      | Não  | Não            | Não               | Senha do usuário                     |

# UserRequest

| Campo      | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                  |
|------------|--------------|------|----------------|-------------------|----------------------------|
| Name       | VARCHAR      | Sim  | Não            | Não               | Nome do usuário (opcional) |
| Password   | VARCHAR      | Sim  | Não            | Não               | Senha do usuário (opcional)|



