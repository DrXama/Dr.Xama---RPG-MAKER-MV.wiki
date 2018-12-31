# Integração do Game Jolt
_Esse plugin permite a integração do Game Jolt ao seu projeto, fornecendo suporte completo da API do Game Jolt aos desenvolvedores._

# Instalação
> Tenha a API do seu jogo no Game Jolt antes de iniciar.<br/>

### Parte 1
_Primeiro vamos pegar o Game ID e o Private Key._<br/>
1. Clique na sua foto, e depois clique no menu **Game Library**.<br/>
2. Escolha o seu jogo.<br/>
3. Clique na engrenagem(Manage Game).<br/>
4. Clique em **Game API**.<br/>
5. Clique em **API Settings**.<br/>
![](https://i.imgur.com/A3asVSF.png)<br/>
![](https://i.imgur.com/Yi2Hkwj.png)<br/>
![](https://i.imgur.com/4UHvz1A.png)<br/>
![](https://i.imgur.com/2W3BzGT.png)<br/>
![](https://i.imgur.com/L2lfj2i.png)<br/>
![](https://i.imgur.com/0f3shuD.png)<br/>
![](https://i.imgur.com/Ijjdn6D.png)<br/>
![](https://i.imgur.com/h3TxGz2.png)<br/>

### Parte 2
_Agora que já estamos com os valores prontos vamos para o RPG MAKER MV_.<br/>
> A instalação do plugin no **MAKER** é padrão.<br/>

![](https://i.imgur.com/4eizilP.png)<br/>
![](https://i.imgur.com/ebb7r1U.png)<br/>

### Parte 3
_Está tudo pronto, agora é só trocar os valores dos parâmetros para os valores que buscamos no **Game Jolt** na **Parte 1**._

# Observações
> Ao sair do jogo todas as sessões dos usuários serão finalizadas.<br/>

> O sistema efetua um **Ping** na sessão do usuário a cada **3600**(milissegundo), para informar que o mesmo se encontra ativo. Por padrão o **Game Jolt** finaliza a sessão do usuário, apos 30 segundos de ausência.<br/>

> Suporte a múltiplos usuários ao mesmo tempo.

# Parâmetros
_Game ID_: ID do seu jogo.<br/>
_Private Key_: Chave de acesso ao seu jogo.<br/>

# Comandos de plugin
_GameJoltAddUser_: Adiciona um novo usuário do Game Jolt ao seu jogo.<br/>
_GameJoltLoginUser_: Inicia a sessão do usuário no jogo.<br/>
_GameJoltLogoutUser_: Finaliza a sessão do usuário no jogo.<br/>

### Exemplos
`GameJoltAddUser Username Game Token`<br/>
`GameJoltLoginUser Username`<br/>
`GameJoltLogoutUser Username`<br/>

# Comandos de script
_$gameTemp.gamejoltScoresUserTable_: Retorna o score do jogador em determinada tabela do **Scoreboards**.

### Exemplos
`$gameTemp.gamejoltScoresUserTable(username, tableID, callback);`<br/>
`$gameTemp.gamejoltScoresUserTable('DrXama', '389349', score => { console.log('Score: ' + score); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- tableID(**String**): ID da tabela no **Scoreboards**.<br/>
- callback(**Function**): Função a ser retornada.<br/>
> O usuário deve está logado para efetuar uma busca pelo score do mesmo.