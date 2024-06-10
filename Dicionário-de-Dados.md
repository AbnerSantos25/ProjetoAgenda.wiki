
# AddressBook
| Campo       | Descrição                                                             | Tipo           |
|-------------|-----------------------------------------------------------------------|----------------|
| Contacts    | Lista de contatos armazenados no livro de endereços.                   | List<Contact>  |

| Método                           | Descrição                                                                                                 | Parâmetros                                     | Retorno   |
|----------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------|-----------|
| AddContact                       | Adiciona um novo contato à lista de contatos.                                                             | `newContact`: Contact                          | void      |
| RemoveContact                    | Remove um contato da lista de contatos pelo ID do contato.                                                 | `contactId`: Guid                              | void      |
| MobilePhoneAlreadyExists         | Verifica se existe algum número de celular duplicado na lista de contatos.                                | `phoneNumber`: string                           | bool      |
| MobilePhoneAlreadyExists (overload)| Verifica se existe algum número de celular duplicado na lista de contatos, excluindo um contato específico.| `phoneNumber`: string, `excludingContactId`: Guid | bool      |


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




