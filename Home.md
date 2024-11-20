Welcome to the PI-4-semestre-2024 wiki!
PI-4-semestre-2024
PI 4 semestre fatec 2024, projeto para portfolio do curso DSM FATEC

Aplicação Web com React
Passos para iniciar o projeto iniciar as 3 pastas
Pasta: [text](https://github.com/KevinBrandao/PI-4-semestre-2024/blob/main/sensor_estatisticas_api) Run: npm i
Run: npm start

[text](https://github.com/KevinBrandao/PI-4-semestre-2024/blob/main/user_login_api) Run: npm i
Run: npm start

[text](https://github.com/KevinBrandao/PI-4-semestre-2024/blob/main/web_front_react) Run: npm i
Run: npm start

Demonstração

Aplicação Mobile com React Native
📖 Descrição do Projeto : Data Weather
O projeto Data Weather foi desenvolvido como parte do Projeto Integrador e consiste em uma aplicação mobile criada com React Native para exibir dados estatísticos de sensores, como temperatura e umidade do ar. A aplicação consome dados de uma API e pode ser executada em dispositivos Android ou emuladores utilizando Expo e Android Studio.

├── mobile/
│ ├── data-weather/
│ │ ├── assets/ # Recursos como imagens
│ │ ├── components/ # Componentes React Native (Login, Dash, etc.)
│ │ ├── App.js # Arquivo principal da aplicação
│ │ └── ...

🚀 Funcionalidades
Dashboard: Apresenta informações gerais de temperatura e umidade.
Gráficos:
Gráfico de barras e linhas para temperatura.
Gráfico de barras e linhas para umidade.
Projeções Estatísticas:
Previsão baseada nos dados capturados pela API.
🛠️ Tecnologias Utilizadas
React Native: Framework para o desenvolvimento mobile.
Expo: Ambiente para testes e execução do projeto.
React Navigation: Para navegação entre as telas.
React Native SVG Charts: Biblioteca para construção dos gráficos.
Node.js: Para a API do sensor.
Axios: Para consumo da API.
⚙️ Pré-requisitos para Rodar o Projeto
1. Clonar o Repositório
Certifique-se de clonar o repositório que contém a aplicação e a API.

2. Instalar Dependências da API
Acesse a pasta sensor_estatisticas_api e execute:

npm install

3. Rodar a API
Dentro da pasta sensor_estatisticas_api, execute:

npm start

Isso iniciará a API localmente na porta 3001.

📱 Rodando a Aplicação Mobile
1. Instalar Dependências do Mobile
Acesse a pasta do projeto mobile:

cd mobile cd data-weather npm install

2. Executar o Projeto
Inicie a aplicação usando o Expo para dispositivos Android ou emuladores:

npx expo start --android

📝 Estrutura do Projeto
.
├── mobile/
│ ├── data-weather/
│ │ ├── assets/ # Recursos como imagens
│ │ ├── components/ # Componentes React Native (Login, Dash, etc.)
│ │ ├── services/ # Configuração da API
│ │ ├── styles/ # Estilos personalizados
│ │ ├── App.js # Arquivo principal da aplicação
│ │ └── ...
├── sensor_estatisticas_api/
│ ├── package.json # Dependências da API
│ ├── index.js # Arquivo principal da API
│ └── ...

📋 Observações
Certifique-se de configurar o IP da sua máquina na API no arquivo api.js em mobile/data-weather/services/.
Para usar um dispositivo físico, ambos o dispositivo e o computador devem estar na mesma rede.
📱 Telas


Tela Login -  É necessário cadastrar usuário em ‘Registrar’ para ter acesso aos recursos do app.



Tela Cadastro - Formulário de Cadastro de usuário com os campos CPF, Nome, E-mail e Senha.



Tela Dashboard -  Mostra dados de Temperatura e Umidade atual do Sensor IoT - Faz uso de consulta da API. Tem uma funcionalidade que fará uma recomendação ao usuário a depender da temperatura e umidade lida pelo sensor. 



Tela Temperatura -  Exibe dados e gráficos detalhados da temperatura a partir das rotas da API desenhadas especificamente para trazer outros dados estatísticos e históricos sobre a temperatura capturada pelo sensor.



Tela Umidade-  Exibe dados e gráficos detalhados da umidade a partir das rotas da API desenhadas especificamente para trazer outros dados estatísticos e históricos sobre a umidade capturada pelo sensor.



Tela Projeção-  Oferece uma análise estatística dos dados coletados pelos sensores, permitindo uma visão preditiva e resumida dos padrões de temperatura e umidade ao longo de um período. Essa funcionalidade foi projetada para atender à necessidade de interpretar tendências com base nos dados históricos fornecidos pela API.