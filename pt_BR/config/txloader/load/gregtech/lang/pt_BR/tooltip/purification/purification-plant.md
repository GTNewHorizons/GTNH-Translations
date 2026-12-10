Bloco controlador principal para a Usina de Purificação de Água
Posicione livremente {color_name:Unidades de Purificação} em um raio de {color_range:{var:distance}} blocos ao longo de cada eixo
Clique com o botão esquerdo neste controlador com um {color_name:{item:gregtech:gt.metaitem.01:32708}} e, em seguida, clique com o botão direito em uma unidade de purificação para vincular
Fornece energia às unidades de purificação vinculadas
{hr}
Funciona em ciclos fixos de processamento de {color_time:{var:cycle} segundos}
Todas as unidades vinculadas seguem este ciclo
{hr}
Toda receita tem uma chance base de sucesso. A taxa de sucesso pode ser aumentada
usando uma parcela da saída alvo como entrada secundária
{color_amount:{var:boost_fluid}%} da produção de saída será consumido em troca de um
aumento aditivo de {color_misc:{var:boost_chance}%} na chance de sucesso
Em caso de falha na receita, cada unidade de purificação tem {color_misc:50%} de chance
de retornar água da mesma qualidade da entrada ou inferior
{hr}
Toda unidade de purificação possui uma janela de configuração para definir a quantidade paralela máxima
Isso escalonará apenas a entrada de água purificada, TODA a saída de fluido e o uso de energia. Outros catalisadores e saídas permanecem inalterados
Alterne o modo de depuração para reduzir o tempo de ciclo para {color_time:{var:debug_cycle} segundos}, mas desative a E/S de água
{hr}
{aqua:{italic:Contaminantes e partículas ionizadas na água podem causar imperfeições significativas em processos}}
{aqua:{italic:delicados relacionados ao corte e à gravação de wafers e chips de silício. É fundamental que}}
{aqua:{italic:a água seja purificada sistematicamente por meio de uma série de processos de purificação cada vez}}
{aqua:{italic:mais precisos e complexos, e este multibloco é o coração da operação}}