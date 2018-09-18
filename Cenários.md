
# Cenários
## Sumário
| ID  |            Nome               |
|-----|-------------------------------|
| C01 | Administrar bloqueio de senha |
| C02 | Desativar o bloqueio de senha |
| C03 | Alterar o bloqueio de senha   |
| C04 | Desbloquear com impressão digital |
| C05 | Bloqueio de senha - tempo esgotado |
| C06 | Exibir notas no Widget |
| C07 | Capturar página da web utilizando o **Evernote Web Clipper**|

## Cenário 01
**Título:**  Administrar bloqueio de senha.

**Objetivo:**  Descrever as opções relacionadas ao bloqueio da **aplicação** com senha.

**Contexto:**

-   **Situação**  - Usuário deseja gerenciar proteção com senha.
-   **Pré-condição**  - Possuir celular e aplicação instalada.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** deseja proteger conteúdo da **aplicação**;
 2. **Usuário** pega o celular e abre a aplicação;
 3. **Usuário** acessa "configurações" no menu principal;
 4. **Usuário** acessa "Informações da conta";
 5. **Usuário** acessa "Administrar bloqueio de senha";
 6. **Usuário** escolhe "Desativar o bloqueio de senha";
 7. **Usuário** escolhe "Alterar o bloqueio de senha";
 8. **Usuário** escolhe "Desbloquear com impressão digital";
 9. **Usuário** escolhe "Bloqueio de senha - tempo esgotado";
 10. **Usuário** escolhe "Exibir notas no Widget".

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.

**Exceção:** Se o **usuário** nunca definiu um **Código de acesso** o mesmo é definido ao clicar em "Administrar bloqueio de senha".

## Cenário 02
**Título:**  Desativar o bloqueio de senha.

**Objetivo:**  Remover bloqueio com senha do aplicativo.

**Contexto:**

-   **Situação**  - Usuário deseja remover bloqueio com senha.
-   **Pré-condição**  - Possuir **código de acesso** definido na aplicação.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** está em "Administrar bloqueio de senha";
 2. **Usuário** clica em "Desativar o bloqueio de senha".

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.
- Possuir **código de acesso** definido

**Exceção:** Usuário não definiu uma senha.

## Cenário 03
**Título:**  Alterar o bloqueio de senha.

**Objetivo:**  Alterar o **código de acesso** utilizado para proteger o aplicativo.

**Contexto:**

-   **Situação**  - **Usuário** deseja alterar seu **código de acesso**.
-   **Pré-condição**  - Possuir **código de acesso** definido na aplicação.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** está em "Administrar bloqueio de senha";
 2. **Usuário** clica em "Alterar o bloqueio de senha";
 3. **Usuário** digita sua nova senha;
 4. **Usuário** repete o novo código de acesso digitado previamente.

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.
- Possuir **código de acesso** definido

**Exceção:** Usuário não definiu uma senha.

## Cenário 04
**Título:**  Desbloquear com impressão digital.

**Objetivo:**  Habilitar ou desabilitar desbloquear com impressão digital.

**Contexto:**

-   **Situação**  - **Usuário** deseja habilitar/desabilitar a opção de desbloquear o aplicativo com a impressão digital salva no celular.
-   **Pré-condição**  - Possuir **código de acesso** definido na aplicação.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** está em "Administrar bloqueio de senha";
 2. **Usuário** ativa ou desativa a opção clicando em "Desbloquear com impressão digital".

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.
- Possuir **código de acesso** definido

**Exceção:** Usuário não definiu uma senha.

## Cenário 05
**Título:**  Bloqueio de senha - tempo esgotado.

**Objetivo:**  Definir um tempo limite após o qual será solicitado que o **usuário** insira novamente o seu **código de acesso**.

**Contexto:**

-   **Situação**  - **Usuário** deseja definir o tempo para que seja cobrado novamente seu **código de acesso**.
-   **Pré-condição**  - Possuir **código de acesso** definido na aplicação.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** está em "Administrar bloqueio de senha";
 2. **Usuário** clica em "Bloqueio de senha - tempo esgotado";
 3. **Usuário** seleciona o tempo limite de sua escolha.

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.
- Possuir **código de acesso** definido

**Exceção:** Usuário não definiu uma senha.

## Cenário 06
**Título:**  Exibir notas no Widget.

**Objetivo:**  Escolher entre exibir ou não notas no **Widget**.

**Contexto:**

-   **Situação**  - **Usuário** deseja habilitar/desabilitar  a opção de exibir notar no Widget.
-   **Pré-condição**  - Possuir **código de acesso** definido na aplicação.

**Atores:**  Usuário.

**Recursos:**

-  Internet;
-  Smartphone;
-  Aplicação instalada;
-  Conta no Evernote.

**Episódios:**

 1. **Usuário** está em "Administrar bloqueio de senha";
 2. **Usuário** ativa ou desativa a opção clicando em "Exibir notas no Widget".

**Restrição:**

- Estar conectado à internet;
- Possuir aplicação instalada (funcionando);
- Possuir conta no Evernote.
- Possuir **código de acesso** definido

**Exceção:** Usuário não definiu uma senha.

## Cenário 07
**Título:**  Capturar página da web utilizando o **Evernote Web Clipper**.

**Objetivo:**  Descrever as opções relacionadas à captura de páginas da web com o Web Clipper.

**Contexto:**

-   **Situação**  - Usuário deseja salvar informações de uma página da web como **nota**.
-   **Pré-condição**  - Possuir conta no app e extensão adicionada ao Google Chrome.

**Atores:**  Usuário.

**Recursos:**

- Internet;
- Conta no Evernote;
- Google Chrome;
- **Evernote Web Clipper**.

**Episódios:**

 1. **Usuário** abre o Google Chrome e navega até a página da web desejada;
 2. **Usuário** clica sobre o ícone do Evernote Web Clipper;
 3. **Usuário** seleciona um **formato de captura**;
 4. **Usuário** seleciona em qual **caderno** deseja salvar a **captura**;
 5. **Usuário** pode adicionar **etiquetas**;
 6. **Usuário** pode adicionar uma observação à **nota**;
 7. **Usuário** salva a **nota**;



**Restrição:**

- Estar conectado à internet;
- Possuir extensão Web Clipper adicionada ao Chrome;

**Exceção:** 

- Usuário pode não salvar a **nota**;
- Falha na conexão com a internet.