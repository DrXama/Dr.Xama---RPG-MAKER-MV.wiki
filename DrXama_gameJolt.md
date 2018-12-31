# Integração do Game Jolt
_Esse plugin permite a integração do Game Jolt ao seu projeto, fornecendo suporte completo da API do Game Jolt aos desenvolvedores._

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