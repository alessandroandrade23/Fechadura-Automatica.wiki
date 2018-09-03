### Funcionalidade 1 - Requisito 1
* **SENDO** a pessoa física que está na porta
* **POSSO** apertar o botão de solicitação
* **PARA** solicitar uma resposta ao proprietário
### Cenário 1: Atuar com sucesso (trancar)
* **Dado** que o fechadura está trancado
* **E** o estado do fechadura consta como trancado 
* **Quando** pressionado o botão da fechadura 
* **Então** o aplicativo recebe uma notificação do equipamento para abrir ou não
* **E** a tranca abre se o usuário confirmar
* **OU**continua trancado, caso o usuário recuse 
* **E** a ação será salva na aba de histórico
### Cenário 2: Atuar com sucesso (destrancar)
* **Dado** que o fechadura está destrancado
* **E** o estado do fechadura consta como destrancado
* **Quando** solicito para trancar via aplicativo
* **Então** o aplicativo transmite o comando para o equipamento
* **E** o equipamento fecha a tranca
* **E** a ação será salva na aba de histórico
### Cenário 3: Falha na atuação (troca de estado inválida)
* **Dado** que o equipamento está ligado
* **Quando** pressiono o botão para enviar a notificação
* **Então** o aplicativo recebe o comando do equipamento para abrir ou não
* **E** o usuário do aplicativo seleciona a opção de abrir
* **E** o estado do equipamento consta como aberto no aplicativo 
* **E** o equipamento não muda de estado
* **E** transmite um erro informando que não pode atuar por já estar ligado
* **E** o aplicativo atualiza o estado do equipamento.

### Funcionalidade 1 - Requisito 2
* **SENDO** um usuário do aplicativo
* **POSSO** enviar comandos para equipamentos
* **PARA** abrir ou fechar a tranca.
### Cenário 1: Enviar comando “sim”
* **Dado** que o botão físico do equipamento foi pressionado
* **E** o aplicativo recebe a notificação 
* **Quando** o usuário escolhe a opção “sim” 
* **Então** o equipamento irá destrancar a fechadura
* **E** a ação será salva na aba de histórico
### Cenário 2: Enviar comando “não”
* **Dado** que o botão físico do equipamento foi pressionado
* **E** o aplicativo recebe a notificação 
* **Quando** o usuário escolhe a opção “não” 
* **Então** o equipamento não irá destrancar a fechadura
* **E** a ação será salva na aba de histórico

### Funcionalidade 1 - Requisito 3
* **SENDO** um usuário do aplicativo
* **POSSO** solicitar no aplicativo
* **PARA** verificar o histórico de atividade.
### Cenário 1: Visualizar tela de histórico
* **Dado** que o celular está ligado
* **E** o aplicativo esteja inicializado
* **Quando** pressiono o botão de visualização
* **Então** o aplicativo lista as atividades executadas
* **E** também o horário da atividade
### Funcionalidade 1 - Requisito 4
* **SENDO** um usuário do android 4.0 ou superior
* **POSSO** inicializar o aplicativo
* **PARA** o uso da aplicação.
### Cenário 1: Inicialização do aplicativo
* **Dado** que o celular possui android 4.0+
* **E** o aplicativo esteja instalado
* **Quando** pressiono o ícone
* **Então** o aplicativo será iniciado
### Cenário 2: Falha na inicialização do aplicativo
* **Dado** que o celular possui android inferior ao 4.0
* **E** o aplicativo esteja instalado
* **Quando** pressiono o ícone
* **Então** o aplicativo não irá iniciar