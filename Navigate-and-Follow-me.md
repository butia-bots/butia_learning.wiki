### Introdução

O robô deve navegar pelos waypoints, seguir o operador em uma distância segura e desviar de obstáculos enquanto isso, no final do teste o robô deve deixar a arena.

### Localizações

Tarefa envolve pontos dentro e fora da arena (talvez o único ponto fora seja a saída e a entrada);

Robô começa na frente da porta;

Todas as portas vão estar abertas, com exceção da porta de entrada.

### Objetos

Podem ser colocados objetos no trajeto do robô.

### Procedimento

- O juiz solicita para o time mover o robô para o start point;
- Juiz da sinal de de inicio e realiza a contagem do tempo;
- Após o sinal a equipe deve sair da arena;
- Juiz segue o robô para caso seja necessário apertar o botão de emergência.
- Robô entra na casa ao abrir a porta.
- Ao entrar, deve navegar até o primeiro waypoint e após para o segundo (podem ter obstáculos no caminho).
- No segundo waypoint o robô aguarda o operador para o follow me. Quando o operador chega, o robô deve memorizar e segui-lo.
  - Memoriza o operador (fase de treino): O robô pode instruir o operador a seguir uma determinada configuração de procedimentos e instrua o operador sobre o que fazer quando o robô precisar parar.
  - Segue o operador: Quando o robô da sinal de que está pronto para o follow me, o operador começa a caminhar (um caminho designado) para ser seguido até que diga que é para parar.
- Operador da o comando para parar de segui-lo (usando as instruções que foram dadas pelo robô na fase de treinamento) e o robô deve voltar para o segundo waypoint.
- Robô deve sair pela porta indicada.

### Pontuações

- Entrar na arena = 25
- Chegar no primeiro waypoint = 150
- Chegar no segundo waypoint = 250
- Seguir o operador = 400
- Chegar no terceiro waypoint = 150
- Sair da arena = 25

Para conferir mais informações sobre a prova, [clique aqui](https://github.com/butia-bots/butia_behavior/tree/master/nodes/navigate_and_follow_me).