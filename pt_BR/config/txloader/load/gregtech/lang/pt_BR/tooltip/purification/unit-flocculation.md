{aqua:{bold:Nível de Água: }}{color_tier:{var:tier}}
Deve ser vinculada a uma Usina de Purificação usando um {color_name:{item:gregtech:gt.metaitem.01:32708}} para funcionar
{hr}
Abasteça com {color_name:{var:input}} para operar
Produz {color_name:{var:waste}} que pode ser reciclado
{hr}
Durante a operação, consumirá TODO o {color_name:{var:input}} na escotilha de entrada
Ao final da receita, para cada {white:{var:per_level} {L}} de {white:{var:input}} consumido
ganhe um aumento aditivo de {color_misc:{var:success}%} na chance de sucesso. Se o total de fluido fornecido não
for um múltiplo de {color_amount:{var:per_level} {L}}, uma penalidade ao sucesso é aplicada usando a fórmula a seguir:
{color_misc:Sucesso}{color_formula: = Sucesso * 2^(-10 * Razão de Excesso)}
{hr}
{aqua:{italic:A terceira etapa na purificação da água é remover contaminantes microscópicos, como poeiras, microplásticos e outros}}
{aqua:{italic:poluentes usando um agente clarificante (neste caso, cloreto de polialumínio) para causar floculação - o processo}}
{aqua:{italic:de agregar partículas suspensas dispersas de uma solução em aglomerados maiores para filtragem posterior.}}