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
_Coloque os arquivos **.html** dentro da pasta **gamejolt** que deve ficar localizada dentro da pasta do raiz do projeto._.<br/>

![](https://i.imgur.com/OKcQyBe.png)<br/>
![](https://i.imgur.com/1HJuNsW.png)<br/>
![](https://i.imgur.com/fZY3ANH.png)<br/>


### Parte 4
_Está tudo pronto, agora é só trocar os valores dos parâmetros para os valores que buscamos no **Game Jolt** na **Parte 1**._

# Observações
> Ao sair do jogo todas as sessões dos usuários serão finalizadas.<br/>

> Todos os comandos relacionados aos usuários, deverão ser feitos apos o login dos usuários. Espere a conclusão do login para iniciar um comandos relacionado a algum usuário.<br/>

> O sistema efetua um **Ping** na sessão do usuário a cada **3600**(milissegundo), para informar que o mesmo se encontra ativo. Por padrão o **Game Jolt** finaliza a sessão do usuário, apos 30 segundos de ausência.<br/>

> Suporte a múltiplos usuários ao mesmo tempo.

# Parâmetros
_Game ID_: ID do seu jogo.<br/>
_Private Key_: Chave de acesso ao seu jogo.<br/>
_Text Connected_: Texto apresentado quando o usuário é conectado.<br/>
_Text Disconnected_: Texto apresentado quando o usuário é desconectado.<br/>
_Text AddPonts_: Texto apresentado quando o usuário marca uma pontuação.<br/>
_Text AddTrophies_: Texto apresentado quando o usuário recebe um troféu.<br/>
_Text RemoveTrophies_: Texto apresentado quando o usuário perde um troféu.<br/>
_Text Login Page_: Textos apresentados na tela de login.<br/>
_Text Logout Page_: Textos apresentados na tela de logout.<br/>

# Comandos de plugin
_GameJoltAddUser_: Adiciona um novo usuário do Game Jolt ao seu jogo.<br/>
_GameJoltLoginUser_: Inicia a sessão do usuário no jogo.<br/>
_GameJoltLogoutUser_: Finaliza a sessão do usuário no jogo.<br/>
_GameJoltScoresAddPoints_: Adiciona o score do usuário a uma tabela do **Scoreboards**.<br/>
_GameJoltScoresAddGuestPoints_: Adiciona o score do convidado a uma tabela do **Scoreboards**.<br/>
_GameJoltTrophiesAddUser_: Adiciona um troféu para o usuário.<br/>
_GameJoltTrophiesRemoveUser_: Remove o troféu do usuário.<br/>
_GameJoltOpenWindowLogin_ : Exibe a janela de login.<br/>
_GameJoltOpenWindowLogout_: Exibe a janela de logout<br/>

### Exemplos
`GameJoltAddUser Username Game Token`<br/>
`GameJoltLoginUser Username`<br/>
`GameJoltLogoutUser Username`<br/>
`GameJoltScoresAddPoints Username TableID Score ScoreLimit`<br/>
`GameJoltScoresAddGuestPoints Guestname TableID Score ScoreLimit`<br/>
`GameJoltTrophiesAddUser Username TrophyID`<br/>
`GameJoltTrophiesRemoveUser Username TrophyID`<br/>

# Comandos de script
_$gameTemp.gameJoltAddUser_: Adiciona um novo usuário do Game Jolt ao seu jogo.<br/>
_$gameTemp.gameJoltLoginUser_: Inicia a sessão do usuário no jogo.<br/>
_$gameTemp.gameJoltLogoutUser_: Finaliza a sessão do usuário no jogo.<br/>
_$gameTemp.gamejoltScoresUserTable_: Retorna o score do jogador em determinada tabela do **Scoreboards**.<br/>
_$gameTemp.gamejoltScoresTables_: Retorna todas as tabelas do **Scoreboards**.<br/>
_$gameTemp.gamejoltScoresAddPoint_: Adiciona o score do usuário a uma tabela do **Scoreboards**.<br/>
_$gameTemp.gamejoltScoresAddGuestPoints_: Adiciona o score do convidado a uma tabela do **Scoreboards**.<br/>
_$gameTemp.gamejoltScoresGetRankTables_: Retorna a classificação de uma pontuação específica em uma tabela do **Scoreboards**.<br/>
_$gameTemp.gamejoltTrophiesUser_: Retorna todos os troféus disponíveis para o usuário.<br/>
_$gameTemp.gamejoltTrophiesAddUser_: Adiciona um troféu para o usuário.<br/>
_$gameTemp.gamejoltTrophiesRemoveUser_: Remove o troféu do usuário.<br/>
_$gameTemp.gameJoltOpenWindowLogin_: Exibe a janela de login.
_$gameTemp.gameJoltOpenWindowLogout_: Exibe a janela de logout.

### Exemplos
`$gameTemp.gameJoltAddUser(username, userToken);`<br/>
`$gameTemp.gameJoltAddUser('DrXama', '4a934x5p');`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- userToken(**String**): Game Token do usuário no Game Jolt.<br/>
> A função irá retornar true se o registro do **usuário** for um sucesso, e irá retornar **false** se o registro não for bem sucedido.<br/>

`$gameTemp.gameJoltLoginUser(username, callback);`<br/>
`$gameTemp.gameJoltLoginUser('DrXama', response => { return console.log(response); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se o login do **usuário** for um sucesso, e irá retornar **false** se o login não for bem sucedido.<br/>

`$gameTemp.gameJoltLogoutUser(username, callback);`<br/>
`$gameTemp.gameJoltLogoutUser('DrXama', response => { return console.log(response); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se o logout do **usuário** for um sucesso, e irá retornar **false** se o logout não for bem sucedido.<br/>

`$gameTemp.gamejoltScoresUserTable(username, tableID, callback);`<br/>
`$gameTemp.gamejoltScoresUserTable('DrXama', '389349', score => { console.log('Score: ' + score); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- tableID(**String**): ID da tabela no **Scoreboards**.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> O usuário deve está logado para efetuar uma busca pelo score do mesmo.<br/>

`$gameTemp.gamejoltScoresTables(callback);`<br/>
`$gameTemp.gamejoltScoresTables(response => { return console.log(response); });`<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função retorna uma lista(**Array**) com todas as tabelas do **Scoreboards**.<br/>

`$gameTemp.gamejoltScoresAddPoint(username, tableID, score, sort, callback);`<br/>
`$gameTemp.gamejoltScoresAddPoint('DrXama', '379357', 100, 45, response => { return console.log(response); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- tableID(**String**): ID da tabela do **Scoreboards**.<br/>
- score(**Number**): Score a ser adicionado.<br/>
- sort(**Number**): Valor máximo da tabela ou do score.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se a adição da pontuação do **usuário** for um sucesso, e irá retornar **false** se a adição da pontuação do **usuário** não for bem sucedida.<br/>

> O valor de **sort** é usado para definir um limite para o valor de **score**, ou seja, se você definir que **score** é 100 e **sort** é **45**, o valor a ser registrado na tabela será **45**.<br/>

`$gameTemp.gamejoltScoresAddGuestPoints(guestname, tableID, score, sort, callback);`<br/>
`$gameTemp.gamejoltScoresAddGuestPoints('convidado001', '379357', 100, 45, response => { return console.log(response); });`<br/>
- guestname(**String**): Nome do convidado.<br/>
- tableID(**String**): ID da tabela do **Scoreboards**.<br/>
- score(**Number**): Score a ser adicionado.<br/>
- sort(**Number**): Valor máximo da tabela ou do score.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se a adição da pontuação do **usuário** for um sucesso, e irá retornar **false** se a adição da pontuação do **usuário** não for bem sucedida.<br/>

> O valor de **sort** é usado para definir um limite para o valor de **score**, ou seja, se você definir que **score** é 100 e **sort** é **45**, o valor a ser registrado na tabela será **45**.<br/>

`$gameTemp.gamejoltScoresGetRankTables(tableID, sort, callback);`<br/>
`$gameTemp.gamejoltScoresGetRankTables('379357', 100, response => { return console.log(response); });`<br/>
- tableID(**String**): ID da tabela do **Scoreboards**.<br/>
- sort(**Number**): Valor máximo da tabela ou do score.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar a classificação da pontuação na tabela do **Scoreboards**.<br/>

`$gameTemp.gamejoltTrophiesUser(username, trophyId, achieved, callback);`<br/>
`$gameTemp.gamejoltTrophiesUser(username, trophyId, achieved, callback);`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- trophyId(**String**): ID do troféu no Game Jolt.<br/>
- achieved(**Boolean**): Se o troféu foi conquistado pelo usuário.
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar uma lista(**Array**) com todos os troféus do usuário.<br/>

> Em **achieved** defina **true** para retornar apenas os troféus conquistados pelo usuário. Defina **false** para retornar apenas os troféus que o usuário não conseguiu. Deixe em branco para recuperar todos os troféus.<br/>

> Em **trophyId** Se você quiser coletar apenas um troféu, passe a ID do troféu. Se você fizer isso, apenas esse troféu será retornado na resposta. Definir um valor para **trophyId** irá ignorar o valor de **achieved**.<br/>

`$gameTemp.gamejoltTrophiesAddUser(username, trophyId, callback);`<br/>
`$gameTemp.gamejoltTrophiesAddUser('DrXama', '101982', response => { return console.log(response); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- trophyId(**String**): ID do troféu no Game Jolt.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se a adição do troféu do **usuário** for um sucesso, e irá retornar **false** se a adição do troféu do **usuario** não for bem sucedida.<br/>

`$gameTemp.gamejoltTrophiesRemoveUser(username, trophyId, callback);`<br/>
`$gameTemp.gamejoltTrophiesRemoveUser('DrXama', '101982', response => { return console.log(response); });`<br/>
- username(**String**): Nome do usuário no Game Jolt.<br/>
- trophyId(**String**): ID do troféu no Game Jolt.<br/>
- callback(**Function**): Função a ser retornada com a resposta.<br/>
> A função irá retornar true se a remoção do troféu do **usuário** for um sucesso, e irá retornar **false** se a remoção do troféu do **usuario** não for bem sucedida.<br/>