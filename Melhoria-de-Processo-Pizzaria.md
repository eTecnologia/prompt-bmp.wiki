<strong>Comentário:<strong><BR>
Este prompot demonstra como fazer a análise de processo para melhoria. Primeiro é feito a descrição da situção atual (AS-IS) e em seguida é feito a descrição da melhoria esperada de acordo com o critério estabelecidos.

**Modelo de Prompt**:<BR>
<strong>Prompt: Cenário de Atual (AS-IS):</strong><BR>
{descrição do cenário atual: AS-IS}

**Instruções: Cenários de Melhoria:**<BR>
{descrição do cenário de melhoria: TO-BE}

**Exemplo de aplicação do Prompt**:<BR>
<strong>Prompt: Cenário de Atual (AS-IS):</strong><BR>
O lead time, o tempo médio de entrega de pedido é de 30 minutos. Cycle Time da preparação do pedido 15 minutos para preparação da pizza e 15 para entrega.Considerando que as entregas são feitas em um raio de 3km da Pizzaria, existem três entregadores, em cada entrega é atendido até 3 pedidos 
por vez.

**Instruções: Cenários de Melhoria:**<BR>
1 - Calcular o lead time para um raio de 5 km, com 3 entregadores e com até 3 entregas por vez.<BR> 
2 - Calcular o lead time para um raio de 5 km, com 4 entregadores e com até 3 entregas por vez.<BR> 
3 - Calcular o lead time para um raio de 4 km, com 3 entregadores e com até 3 entregas por vez.<BR>
4 - Calcular o lead time para um raio de 4 km, com 4 entregadores e com até 3 entregas por vez.<BR>

Definir qual é melhor cenário seguido o critério: Menor lead time e menor quantidade de entregadores

**#Refinar. Refinar é a arte melhorar a escrita do prompt:**<BR>
**Instruções:**<BR>
Elaborar 3 cenários para 6km, 5km, 4km, variando a quantidade de entregadores de 3 a 6 para cada cenário.
Selecionar e apresentar o melhor cenário seguido o critério: Menor lead time e menor quantidade de entregadores