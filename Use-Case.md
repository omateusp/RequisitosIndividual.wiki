## Use Case
### Diagramas
#### Administrar bloqueio de senha
![Diagrama Administrar Bloqueio de senha](https://i.imgur.com/3llHLE5.png)
#### Evernote Web Clipper
![enter image description here](https://i.imgur.com/VMCA0sY.png)
### Especificação de casos de uso

#### UC01 - Administrar bloqueio de senha
**Descrição**

Este caso de uso permite ao usuário acesso às configurações relacionadas ao bloqueio de senha.

**Atores**

Usuário.

**Pré-condições**

O usuário deve estar logado na aplicação e ter conexão com a internet.

**Pós-condições**

O usuário deverá ter alguma alteração relacionada à senha modificada.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário pode Desativar o bloqueio de senha(UC05);
5. O usuário pode Alterar a senha de bloqueio(UC06);
6. O usuário pode Ativar o bloqueio com impressão digital(UC08);
7. O usuário pode Alterar tempo para que seja informada a senha novamente(UC09);
8. O usuário conclui as alterações relacionadas ao bloqueio de senha.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC02 - Informar senha ao aplicativo
**Descrição**

Neste caso de uso o usuário informa sua senha ao aplicativo.

**Atores**

Usuário.

**Pré-condições**

O aplicativo pede que informe a senha.

**Pós-condições**

O conteúdo do aplicativo deve ser desbloqueado.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha(UC02).

**Fluxo alternativo**
1. O usuário abre o aplicativo;
2. O usuário precisa informar a senha(UC02).

**Fluxos de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC03 - Verificar senha
**Descrição**

Neste caso de uso o aplicativo verifica se a senha é válida.

**Atores**

Evernote.

**Pré-condições**

O aplicativo pede que informe a senha.

**Pós-condições**

Validação da senha.

**Fluxo principal**

1. O usuário abre o aplicativo;
2. O usuário precisa informar a senha(UC02);
3. A senha é verificada(UC03).

**Fluxo alternativo**
1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O aplicativo verifica a senha informada(UC03).

**Fluxos de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC04 - Notificar que a senha é inválida ao usuário
**Descrição**

Neste caso de uso o aplicativo notifica ao usuário que a senha informada é inválida.

**Atores**

Evernote.

**Pré-condições**

Validação da senha.

**Pós-condições**

Usuário notificado sobre invalidez da senha.

**Fluxo principal**

1. O usuário abre o aplicativo;
2. O usuário precisa informar a senha(UC02);
3. A senha é verificada(UC03);
4. A senha é inválida e o usuário é notificado(UC04).

**Fluxo alternativo**
1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O aplicativo verifica a senha informada(UC03).
5. A senha é inválida e o usuário é notificado(UC04).

**Fluxos de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC05 - Desativar o bloqueio de senha
**Descrição**

Este caso de uso permite ao usuário desativar o bloqueio de senha.

**Atores**

Usuário.

**Pré-condições**

O usuário deverá possuir uma senha de bloqueio.

**Pós-condições**

O usuário deverá ter o bloqueio de senha desativado.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Desativar o bloqueio de senha";
5. Senha é desativada e usuário retorna à página anterior.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC06 - Alterar a senha de bloqueio
**Descrição**

Este caso de uso permite ao usuário alterar a senha de bloqueio.

**Atores**

Usuário.

**Pré-condições**

O usuário deverá possuir uma senha de bloqueio.

**Pós-condições**

O usuário deverá ter a senha de bloqueio alterada.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Alterar a senha de bloqueio";

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC07 - Informar nova senha ao app
**Descrição**

Neste caso de uso o usuário informa sua nova senha ao app.

**Atores**

Usuário.

**Pré-condições**

O usuário clica em alterar a senha.

**Pós-condições**

O usuário terá sua senha alterada.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Alterar a senha de bloqueio";
5. O usuário informa nova senha ao app(UC07);
6. O usuário tem sua senha alterada.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC08 - Desbloquear com impressão digital
**Descrição**

Este caso de uso permite ao usuário ativar desbloqueio com impressão digital.

**Atores**

Usuário.

**Pré-condições**

O usuário deve possuir bloqueio de senha ativo.

**Pós-condições**

O usuário poderá desbloquear o app com a impressão digital.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Ativar o bloqueio com impressão digital"(UC08);
5. O desbloqueio com impressão digital é ativo.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC09 - Alterar tempo para que seja informada a senha novamente
**Descrição**

Este caso de uso permite ao usuário decidir o intervalo de tempo para que seja necessário informar a senha novamente.

**Atores**

Usuário.

**Pré-condições**

O usuário deverá possuir bloqueio com senha ativo.

**Pós-condições**

Tempo para informar senha novamente alterado.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Alterar tempo para que seja informada a senha novamente"(UC09).

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC10 - Informar tempo limite ao app
**Descrição**

Neste caso de uso o usuário informa o tempo limite ao app.

**Atores**

Usuário.

**Pré-condições**

O usuário clicar em alterar tempo para que seja informada a senha novamente.

**Pós-condições**

Tempo para informar senha novamente alterado.

**Fluxo principal**

1. O usuário abre configurações;
2. O usuário clica em "Administrar bloqueio de senha";
3. O usuário insere sua senha;
4. O usuário clica em "Alterar tempo para que seja informada a senha novamente"(UC09);
5. O usuário informa tempo limite ao app(UC10);
6. Tempo limite é modificado.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC11 - Salvar nota a partir de página da web
**Descrição**

Este caso de uso permite ao usuário salvar uma nota a partir de uma página da web.

**Atores**

Usuário.

**Pré-condições**

O usuário precisa possuir extensão do google chrome instalada e estar logado em sua conta.

**Pós-condições**

Nota salva a partir de página da web.

**Fluxo principal**

1. O usuário clica no ícone da extensão;
2. O usuário pode Adicionar observações à nota;
3. O usuário pode Adicionar etiquetas à nota;
4. O usuário seleciona o formato de captura(UC12);
5. O usuário Seleciona em qual caderno salvar a nota(UC15);
6. Nota é salva.

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC12 - Selecionar formato de captura
**Descrição**

Neste caso de uso o usuário seleciona formato de captura da nota.

**Atores**

Usuário.

**Pré-condições**

O usuário precisa clicar no ícone da extensão.

**Pós-condições**

Formato de captura selecionado.

**Fluxo principal**

1. O usuário clica no ícone da extensão;
2. O usuário seleciona o formato de captura(UC12);

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC13 - Adicionar etiquetas
**Descrição**

Este caso de uso permite ao usuário adicionar etiquetas a uma nota salva pelo Evernote web clipper.

**Atores**

Usuário.

**Pré-condições**

O usuário precisa clicar no ícone da extensão.

**Pós-condições**

Etiqueta adicionada à nota.

**Fluxo principal**

1. O usuário clica no ícone da extensão;
3. O usuário adiciona etiqueta(s) à nota(UC13);

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC14 - Adicionar observações
**Descrição**

Este caso de uso permite ao usuário adicionar observações a uma nota salva pelo Evernote web clipper.

**Atores**

Usuário.

**Pré-condições**

O usuário precisa clicar no ícone da extensão.

**Pós-condições**

Etiqueta adicionada à nota.

**Fluxo principal**

1. O usuário clica no ícone da extensão;
3. O usuário adiciona observação(ões) à nota(UC14);

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.

#### UC15 - Selecionar em qual caderno salvar a nota
**Descrição**

Neste caso de uso o usuário seleciona em qual caderno deseja salvar a nota.

**Atores**

Usuário.

**Pré-condições**

O usuário precisa clicar no ícone da extensão.

**Pós-condições**

Caderno para salvar nota selecionado.

**Fluxo principal**

1. O usuário clica no ícone da extensão;
2. O usuário seleciona em qual caderno salvar a nota(UC15).

**Fluxo de exceção**

**FE01 - Conexão com a Internet**  
Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro.