---
navigation:
  title: Prospecção Compartilhada
  parent: qol.md
  icon: gregtech:gt.detrav.metatool.01:100
categories:
- Quality Of Life
author: Skorched
date: 2026-05-16
---

# Prospecção Compartilhada
O Visual Prospecting recebeu uma enorme melhoria de qualidade de vida ao reformular como funciona no multijogador. Novas prospecções encontradas agora serão compartilhadas instantaneamente com todos os membros de uma mesma equipe ([Equipe GTNH](../misc/gtnh_teams.md) para ser específico)! Para aqueles jogadores que já usaram a <Color id="RED">Prospecção Compartilhada (Shared Prospecting)</Color> no passado, a funcionalidade é basicamente a mesma, mas funcionando e otimizada.

Além disso, a prospecção de fluidos subterrâneos ficou mais fácil de distinguir com a adição de sobreposições coloridas para cada fluido, usando as mesmas cores encontradas nas ferramentas de prospecção de níveis mais altos!

Como parte dessa reformulação,

| Comando | Nível de Permissão | Efeito |
| --------------- | --------------- | --------------- |
| `/vp_client_cache_reset` | - | Redefine o cache de prospecções do lado do cliente |
| `/vp team info [detailed]` | 0 | Mostra informações sobre a sua equipe |
| `/vp_team_info <player> [detailed]` | 2 | Mostra informações sobre a equipe de um jogador alvo |
| `vp_admin team upload <player>` | 2 | Envia as prospecções do cache de um jogador para a equipe |
| `/vp_admin team clear` | 2 | Limpa as prospecções da equipe |
| `/vp_admin servercache rebuild all` | 4 | Reconstrói o cache no servidor |
| `/vp_admin servercache rebuild spawn` | 4 | Reconstrói o cache no servidor para os chunks de spawn |