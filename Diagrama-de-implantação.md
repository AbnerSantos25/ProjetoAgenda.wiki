
Nesta imagem, exibe o diagrama de implantação do sistema, onde é possível perceber que 
todos os componentes do mesmo são executados localmente.

![Diagrama de Implantação.](https://i.ibb.co/bbHbVrt/Diagrama-de-Implanta-o.png)

%% Diagrama de Implantação

%% Participantes
participant Usuário
participant ServidorApp as "Servidor de Aplicação"
participant ArmazenamentoDados as "Armazenamento de Dados"

%% Estilos dos participantes
style Usuário, ServidorApp, ArmazenamentoDados fill:#f9f,stroke:#333,stroke-width:2px

%% Conexões
Usuário --> ServidorApp: Interage com o aplicativo
ServidorApp --> ArmazenamentoDados: Acessa os dados

%% Legenda
legend
  Usuário: Usuário final
  ServidorApp: Servidor de Aplicação
  ArmazenamentoDados: Armazenamento de Dados
end
