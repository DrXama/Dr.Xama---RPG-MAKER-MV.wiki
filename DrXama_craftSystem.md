# Introdução
**Crie suas receitas de craft e tenha a eficiente de um sistema de craft. Deixe o jogador sentir a emoção de criar uma receita. Um sistema complexo e objetivo, com textos intuitivos para facilitar a criação de novas receitas.**
# Texto de conclusão
**Você pode usar o comando ${nome} para retornar o nome da receita**
# Tipo de classe
**Você pode deixar a lista vazia para possibilitar todas as classes de preparar a receita, caso você deixe algum item na lista com o Id 0(None) o sistema assume o valor 1**
# Lista de ingredientes
**Sua receita pode ter ingredientes ou não, você escolhe. Deixe a lista vazia para o jogador preparar a receita sem ingredientes.**
# Obtem
**Sua receita pode gerar alguma coisa ou não, você escolhe. Deixe a lista vazia para não receber nada por preparar a receita.**
# Suporte
## Os comandos a seguir devem ser usados enquanto a receita está sendo preparada!
1. Retorna a receita em preparo: $gameSystem.craftSystem_recipeCraftActive();
2. Retorna se o preparo foi finalizado: $gameSystem.craftSystem_recipeCraftIsComplete();
3. Retorna os itens obtidos pela receita: $gameSystem.craftSystem_recipeCraftItemsObtidos();
4. Retorna os ingredientes retirados pela receita: $gameSystem.craftSystem_recipeCraftItemsRetirados();