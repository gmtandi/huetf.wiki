# HueTF -> FortressOne Q/A

### Q: Minhas armas estão em botões diferentes, como retorno ao original?
**A:** Basta colocar no seu cfg `setinfo owi 1`

### Q: Não gostei do som de granada do FortressOne, como troco?
**A:** Colocar o seu som de granada favorito na pasta `fortress/sound/` com o nome de grentimer.wav. Se não funcionar, entrar no pak0.pk3 e apagar o arquivo `sound/grentimer.wav`

### Q: Meus configs de classe não estão executando, o que eu faço?
**A:** Parece que `setinfo exec_class on` do HueTF não funciona para o FortressOne, que pede `setinfo exec_class 1`. Como sugestao, você pode manter seu `setinfo exec_class on` e adicionar `setinfo ec 1` no seu config para funcionar tanto no HueTF quanto no FortressOne

