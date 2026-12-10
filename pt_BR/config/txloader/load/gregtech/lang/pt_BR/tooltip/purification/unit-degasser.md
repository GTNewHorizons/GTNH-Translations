{aqua:{bold:Nível de Água: }}{color_tier:{var:tier}}
Deve ser vinculada a uma Usina de Purificação usando um {color_name:{item:gregtech:gt.metaitem.01:32708}} para funcionar
{hr}
No início da operação, a {color_name:{var:control_hatch}} emitirá um sinal de redstone
Para que a receita tenha sucesso, você precisará decodificar corretamente as instruções no sinal
Para decodificar o sinal, interprete a intensidade do sinal como um número de 4 bits de 0 a 15
Considere o bit menos significativo como bit 1 e o mais significativo como bit 4
{hr}
{white:{bold:Bit 1: }}{color_misc:{bold:Borbulhamento de Ozônio por Gás Inerte}}
Se este bit estiver ativo, você deve inserir um {color_name:gás inerte} na máquina
Para determinar qual gás inserir, interprete os bits {color_misc:2-3} como um número de 2 bits
0: {white:{var:gas0_amount} {L} {var:gas0}} / 1: {white:{var:gas1_amount} {L} {var:gas1}} / 2: {white:{var:gas2_amount} {L} {var:gas2}} / 3: {white:{var:gas3_amount} {L} {var:gas3}}
{hr}
{white:{bold:Bit 2: }}{color_misc:{bold:Deionização Supercondutiva}}
Se este bit estiver ativo, você deve inserir {white:{var:supercon_amount} {L}} de {white:Base Supercondutora Fundida}
Usar um supercondutor de nível maior fornece saída bônus
Multiplicador de saída: {tier-color-name:tier0}: {white:{var:mult0}x} / {tier-color-name:tier1}: {white:{var:mult1}x} / {tier-color-name:tier2}: {white:{var:mult2}x} / {tier-color-name:tier3}: {white:{var:mult3}x} / {tier-color-name:tier4}: {white:{var:mult4}x}
{hr}
{white:{bold:Bit 3: }}{color_misc:{bold:Extração a Vácuo Diferencial Gerada Gravitacionalmente}}
Se este bit estiver ativo, você deve inserir {white:{var:catalyst_amount} {L}} de {white:{var:catalyst}}
{hr}
{white:{bold:Bit 4: }}{color_misc:{bold:Processo de Assentamento Seldoniano}}
Se este bit estiver ativo, {color_note:DESCONSIDERE} todos os outros bits e não insira nada
{hr}
{white:{bold:Nenhum bit: }}{color_misc:{bold:Sobrecarga da Máquina}}
Em casos raros, a máquina pode sobrecarregar e não emitir nenhum sinal de controle
Para evitar danos à máquina, insira {color_cold:{var:coolant_amount} {L}} de {color_cold:{var:coolant}}
{hr}
A receita só pode ter sucesso se o sinal inteiro for decodificado corretamente
Inserir qualquer fluido não solicitado pelo sinal sempre anulará a receita
{hr}
{aqua:{italic:O penúltimo estágio da purificação da água, a sétima etapa, é uma série irregular de processos}}
{aqua:{italic:complexos projetados para remover quaisquer materiais residuais deixados pelos descontaminantes das}}
{aqua:{italic:etapas anteriores, como íons energéticos, ácidos, clarificadores ou gases. Dependendo do que o Desgaseificador}}
{aqua:{italic:detectar na água, ele solicitará vários materiais para concluir os processos listados acima.}}