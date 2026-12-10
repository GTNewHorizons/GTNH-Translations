{aqua:{bold:Nível de Água: }}{color_tier:{var:tier}}
Deve ser vinculada a uma Usina de Purificação usando um {color_name:{item:gregtech:gt.metaitem.01:32708}} para funcionar
{hr}
O valor inicial de pH a cada ciclo varia de {color_misc:{var:ph_min}} a {color_misc:{var:ph_max} pH}
Se o valor de pH estiver dentro de {color_misc:{var:ph_deviation} pH} de {var:ph_neutral} pH ao final do ciclo, a receita sempre será bem-sucedida
Caso contrário, a receita sempre falhará
Use um {color_name:{var:sensor}} para ler o valor atual de pH
Por segurança, a máquina desligará se o pH cair abaixo de 0 ou ultrapassar 14
{hr}
A cada {color_time:{var:interval}} ticks, consome TODO {color_name:{var:alkaline}} e {color_name:{var:acid}} nas escotilhas especiais
{color_mechanic:Aumenta} o valor de pH em {color_amount:{var:ph_per_dust} pH} por {color_name:{var:dust}}
{color_mechanic:Reduz} o valor de pH em {color_amount:{var:ph_per_acid} pH} por {white:10 {L}} de {white:{var:acid}}
{hr}
{aqua:{italic:A quarta etapa da purificação da água é neutralizar a solução e levar seu pH a exatamente 7, tornando}}
{aqua:{italic:a solução inerte, sem atividade de íons de hidrogênio além da anfotericidade natural da água. Ácidos e bases dos solos}}
{aqua:{italic:e da geologia causam variações naturais de alcalinidade na água, o que pode provocar reações corrosivas em materiais}}
{aqua:{italic:sensíveis. Isso torna necessário o uso dos respectivos agentes neutralizantes para equilibrar o pH da água.}}