# Feature: Login

## Introdução

Essa feature compreende os fluxos de login, logoff e de cadastro do usuário no sistema do aplicativo. O login corresponde apenas a um formulário, mas o cadastro compreende o formulário inicial para informações básicas e também a apresentação das funcionalidades mais importantes do aplicativo para o usuário.

A apresentação das features acontece de maneira optativamente interativa, sendo a maneira mais eficiente de apresentar o escopo do aplicativo com clareza sem que o usuário precise de um processo extenuante de preenchimento de formulários.

## Terminologia

-   Onboarding: das features mais importantes com modais correspondentes.
-   Cadastro: preenchimento de formulário e inserção com sucesso dos dados do usuário.
-   Login: preenchimento de formulário e ínicio de seção com sucesso dos dados do usuário.
-   Logoff: desconexão do usuário com a sessão e com o servidor.

## Fluxo

Para que o usuário passe pelo **processo completo de onboarding** teremos os seguintes passos:

_"O usuário inicializa a aplicação e se depara com a tela de login onde opta por criar uma conta. O formulário de cadastro é preenchido com as informações pertinentes para um cadastro básico. Ao longo do preenchimento ele é apresentado com parâmetros para a validade da sua senha e email e se os obedecer, terá um cadastro efetuada com sucesso. Após receber do servidor que o cadastro foi realizado, a página de confirmação é mostrada e o usuário opta por começar a utilizar o aplicativo."_

_"O usuário é então apresentado com uma interface de navegação modelo galeria (ele pode passar para o lado as telas que lhe forem mostradas) e pode optar por interagir ou não com elas. Chegando ao final, ele concluí seu onboarding, conhecendo mais sobre as funcionalidades do aplicativo e tem acesso a tela de visualização geral."_

Para que o usuário passe pelo **login** teremos os seguintes passos:

Para que o usuário passe pelo **logoff** teremos os seguintes passos:

## Entregas

Logo, as interfaces envolvidas nesse processo são:

-   [x] Splash screen 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=1602%3A1780)
-   [ ] Interface de Início e Login: Formulário 🔥
    -   [x] Implementação da UI 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=1899%3A2252)
    -   [x] Validação dos formulários 🔥
    -   [ ] Integração com view de login do servidor 🔥
-   [ ] Interface de Cadastro: Formulário
    -   [x] Implementação da UI 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=831%3A18)
    -   [x] Validação dos formulários 🔥
    -   [ ] Integração com view de cadastro do servidor 🔥
-   [ ] Interface Onboarding
    -   [ ] Interface de Confirmação de Cadastro 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=1602%3A1709)
    -   [ ] Interface de apresentação para feature Movimentação Comum 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=1961%3A2156)
            
    A interface permite que o usuário insira a sua quantia atual de dinheiro, para realizar um "balanço de caixa" e essa quantia é efetivada como uma movimentação comum e deixa eleva o seu saldo ao valor que o usuário possui atualmente.
    -   [ ] Interface de apresentação para feature Despesas Fixas
    -   [ ] Interface de apresentação para feature Dívida
-   [ ] Interface de Inicio pós-login (Visualização Geral) 🔥 [Figma](https://www.figma.com/file/qoMbCtqSmMv3cpp6OPkx6u/Serase?node-id=1962%3A222)
-   [ ] Interface de Menu de Configurações
    -   [ ] Botão de Logoff

    ### Necessidades

    -   View de Login 🔥
    -   View de Cadastro 🔥
    -   View de Logoff 🔥
    -   Funcionalidade de Adição de Movimentação Comum 🔥
    -   Feature Despesa Fixa
    -   Feature Dívida

    ### Gerenciamento de Erro

    Todas mensagens de erro emitidas devem ser feitas através do método toast (implementado pelo React Native), sem implementação de um componente para notificação de erro.

## Fora de Escopo

Fluxos de "esqueci minha senha" e "entrar com o Google" estão fora do escopo do aplicativo.

## Futuramente

-   Criar e implementar os itens de onboarding para feature Dívida.
-   Criar e implementar os itens de onboarding para feature Despesas Fixas.

Estes não se encontram na entrega atual pois essas features foram deixadas para a próxima entrega.

## Recursos

-   [Formik](https://formik.org/) para criação de formulários.
-   [Yup](https://github.com/jquense/yup) para validação de formulários.
-   [React Native View Pager](https://github.com/callstack/react-native-viewpager) para interfaces roláveis do onboarding.
-   [Toast Android](https://reactnative.dev/docs/toastandroid) para mensagens de erro.
