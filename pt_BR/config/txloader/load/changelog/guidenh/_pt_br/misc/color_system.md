---
navigation:
  title: Sistema Completo de Cores
  parent: misc.md
  icon: gregtech:gt.metaitem.02:32415
categories:
- Mudanças Diversas
author: Skorched
date: 2026-05-20
---

# Sistema Completo de Cores
O que é a vida sem um pouco de <Color id="GREEN">Cor!</Color> O GTNH agora tem um sistema completo de cores totalmente integrado! Isso funciona com missões, placas, bigornas, chat e praticamente em qualquer lugar onde texto seja renderizado!

## Recursos Incluídos
- Todas as 16 cores clássicas - basta digitar "\&" e um código de cor!
- Cores hexadecimais RGB - qualquer uma das 16 milhões de cores
- Gradientes - crie transições suaves de cores
- Texto arco-íris - ei, por que não?
- Texto ondulado - texto saltitante animado
- Negrito, itálico, sublinhado e mais - combinados livremente com qualquer cor

# Uso
Simplesmente digite a cor antes do seu texto e tudo ficará nessa cor até que você use outra cor ou redefina com `\&r`.
## Cores Vanilla:

| Código | Cor |
| -------------- | --------------- |
| `\&0` | <Color id="BLACK">Preto</Color> |
| `\&1` | <Color color="#0000AA">Azul Escuro</Color> |
| `\&2` | <Color color="#00AA00">Verde Escuro</Color> |
| `\&3` | <Color color="#00AAAA">Ciano Escuro</Color> |
| `\&4` | <Color color="#AA0000">Vermelho Escuro</Color> |
| `\&5` | <Color color="#AA00AA">Roxo Escuro</Color> |
| `\&6` | <Color color="#FFAA00">Dourado</Color> |
| `\&7` | <Color color="#AAAAAA">Cinza</Color> |
| `\&8` | <Color color="#555555">Cinza Escuro</Color> |
| `\&9` | <Color color="#5555FF">Azul</Color> |
| `\&a` | <Color color="#55FF55">Verde</Color> |
| `\&b` | <Color color="#55FFFF">Ciano</Color> |
| `\&c` | <Color color="#FF5555">Vermelho</Color> |
| `\&d` | <Color color="#FF55FF">Roxo Claro</Color> |
| `\&e` | <Color color="#FFFF55">Amarelo</Color> |
| `\&f` | <Color color="#FFFFFF">Branco</Color> |


## Formatação:
| Código | Efeito |
| -------------- | --------------- |
| `\&l` | __Texto em Negrito__ |
| `\&o` | _Texto em Itálico_  |
| `\&n` | <u>Texto Sublinhado</u> |
| `\&m` | ~~Texto Tachado~~ (Tachado) |
| `\&k` | Texto Ofuscado (Não renderizado para maior clareza)|
| `\&z` | Texto Ondulado |
| `\&r` | Redefine para a digitação normal|


## Cores Hexadecimais RGB:
16 cores não são suficientes? Crie as suas próprias! Você pode usar qualquer código hexadecimal válido (ou usar um seletor de cores online se ficar sem ideias)
| Código | Cor |
| -------------- | --------------- |
| `\&#FF6B4A` | <Color color="#FF6B4A">Laranja Coral</Color> |
| `\&#4ECDC4` | <Color color="#4ECDC4">Verde-Azulado Suave</Color> |
| `\&#7B68EE` | <Color color="#7B68EE">Azul Ardósia</Color> |
| `\&#FF69B4` | <Color color="#FF69B4">Rosa Choque</Color> |


## Gradientes:
Ao digitar `\&g` seguido de duas cores hexadecimais válidas, um gradiente será criado entre as duas cores especificadas! Experimente digitar `\&g\&#FF0000\&#FFFF00<SeuTextoAqui>` para fazer fogo!

Um tipo especial de gradiente tem seu próprio código especial! Digite `\&q` para efeitos de Arco-Íris!