### Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do sistema.

![Diagrama de Casos de Uso.](https://i.ibb.co/ngRdPNx/caso-de-uso.png)

## Casos de Uso da Agenda Telefônica

### 1. Gerenciar Contatos
**Descrição:** Este é um caso de uso geral que encapsula as funcionalidades de adicionar, visualizar, editar e remover contatos da agenda. Ele serve como um ponto de entrada para o gerenciamento de informações dos contatos.

**Ator Principal:** Usuário

### 2. Adicionar Contato
**Descrição:** Permite ao usuário inserir um novo contato na agenda telefônica. O usuário deve fornecer informações essenciais como nome, número de telefone, e possivelmente outros detalhes como e-mail, endereço, etc. Antes de adicionar o contato, o sistema pode invocar o caso de uso "Validar Duplicidade" para garantir que o contato não esteja duplicado na agenda.

**Ator Principal:** Usuário

### 3. Visualizar Contato
**Descrição:** Habilita o usuário a visualizar os detalhes de um contato específico. O usuário pode selecionar um contato da lista para ver todas as suas informações detalhadas. Este caso de uso é útil para conferir dados ou para escolher um contato antes de realizar outras operações como editar ou remover.

**Ator Principal:** Usuário

### 4. Editar Contato
**Descrição:** Este caso de uso permite ao usuário modificar as informações de um contato existente. O usuário pode alterar dados como nome, número de telefone, endereço, entre outros. Após a edição, o sistema pode realizar uma validação para checar se não há conflitos ou erros nas novas informações.

**Ator Principal:** Usuário

### 5. Remover Contato
**Descrição:** Oferece ao usuário a opção de excluir um contato existente da agenda. Normalmente, o sistema solicita uma confirmação antes de proceder com a remoção para evitar exclusões acidentais.

**Ator Principal:** Usuário

### 6. Validar Duplicidade
**Descrição:** Este caso de uso é invocado principalmente durante a adição ou edição de contatos. O sistema verifica se já existe um contato com informações semelhantes (como nome e número de telefone) na agenda. Se houver duplicidade, o sistema alerta o usuário e pode solicitar ação adicional, como a modificação das informações do contato ou a confirmação de que deseja manter os contatos duplicados.

**Ator Principal:** Sistema (invocado pelo usuário indiretamente)
