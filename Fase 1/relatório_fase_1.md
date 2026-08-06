#Tópicos

## O que são?
Um tópico é são canal de comunicação que nós usam para transmitir e receber dados com fluxo contínuo. Na estrutura desse canal temos o publisher que é quem publica os dados no tópico, e o Subsreiber que é quem recebe os dados, é o assinante do tópico. Os topicos podem  ter relaçoes de n para n, ou seja, podem ter varios nós publicando em um tópico e vários nós inscreitos nesses tópicos. 
 A situação em que é usa tópicos é quando a comunicação precisa ser continua em tempo real, por exemplo, leitura de sensores.
 
 Exemplo: No caso da marta, no contexto da navegação, o robo precisa mapear o ambiente e se localizar. Logo, um nó responsável pelo sensor lidar vai ler os dados desse sensor e publicar em um tópico. O nó slam é inscrito nesse tópico para receber esses dados e assim utliza-los para contruir o mapa e uma estimativa da posição do robo. Aliás, um exemplo de pacote que encontrei foi o hector_slam.
 
#Services

## O que são?
Services são outro meio de comunicação entr nós, mas diferentes dos tópicos que tem um fluxo continuo, services fornecem dados apenas quando solicitados, é uma interação de solicitação e resposta sincrona entre service client e service service. Além disso, eles podem executar uma ação e retornar um resultado. É ideal para operações de curta duração, e não é possivel cancelar depois de ja ter feito a requisição. A situação em que, geralemente, usa-se services é quando um nó precisa fazer uma confirmação ou solicitação pontual a outro nó. Exemplo, no caso do simulador da tartaruga, temos serviços para resetar, limpar o rastro da tartaruga, teletransportar ela para outro lugar, são solicitações pontuais. 

Exemplo: Um serviço poderia ser utilizado para consultar o status dos sensores. Um nó poderia solicitar ao nó responsavel por um sensor o seu estado de funcionamento, o qual responderia se esta ativo ou não.

#Actions

## O que são? 
Assim como os serviços elas também executam ações, porém, essas podem ser canceladas e, além disso, ações dão feedbaks sobre a operação. A estrutura é parecida com o service, também tem um action cliente e um action service. O ideal é usar em operações de longa duração ou que exijam mais complexidade. 

Exemplo: Na marta, podemos usar naveação como um exemplo de actions. Um nó responsavel pelo pplanejtamento de rota poderia enviar ao robo um objtivo de andar em linha reta por tantos metros, durante a execução da operação o servidor action envia feedbacks sobre o progresso da navegação e no final informaria o resultado.

