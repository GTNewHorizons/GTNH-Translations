<NoInclude>
  # Modelo de Propriedades de Máquina

  ## Parâmetros
  | nome | tipo | detalhes |
  | --- | --- | --- |
  | tier | `string` | Nível de desbloqueio da máquina |
  | size | `string` | Tamanho da máquina (CxLxA). Pode usar `Varies` para representar máquinas redimensionáveis |
  | power | `PowerEnum?` | Restrição de Válvula de Energia/Dínamo. padrão="regular" |
  | oc | `OCEnum?` | Propriedade de Overclock. padrão="imperfect" |
  | reqMaintenance | `boolean?` | Manutenção Necessária, padrão=false |
  | pollution | `number?` | Poluição que a máquina gera em gibbl/s. padrão=sem poluição |
  | reqMuffler | `boolean?` | Válvula Silenciadora necessária, padrão=false |

  ## Tipo
  ### PowerEnum
- `regular`: Regular
- `any`: Qualquer Válvula permitida, inclui Válvulas Multi-Amp e Laser
- `unlockable`: Regular, mas melhorar o nível pode desbloquear restrições
- `none`: Nenhuma
- `under4a`: Menor que 4A
- `varies`: Varia

  ### OCEnum 
- `imperfect`: Imperfeito
- `perfect`: Perfeito
- `unique`: Único
- `none`: Nenhum
- `mixed`: Misto
- `varies`: Varia

  ## Exemplos
  ```mdx
  <Template name="properties"
    tier="MV"
    size="10x10x10"
    reqMaintenance
    pollution="100"
    reqMuffler
  />
  ```
</NoInclude>

<IncludeOnly>
  <table>
    <thead><tr><th>Propriedade</th><th>Detalhes</th></tr></thead>
    <tbody>
      <tr><td>Nível de Desbloqueio</td><td><Param name="tier">&cNenhum Nível Fornecido&r</Param></td></tr>
      
      <tr><td>Tamanho da Estrutura (CxLxA)</td><td><Param name="size">&cNenhum Tamanho Fornecido&r</Param></td></tr>
      
      <tr>
        <td>Energia</td>
        <td>
          <Switch test="power">
            <Case value="any">Qualquer Válvula permitida, inclui Válvulas Multi-Amp e Laser</Case>
            <Case value="unlockable">Regular, mas melhorar o nível pode desbloquear restrições</Case>
            <Case value="none">Nenhuma</Case>
            <Case value="under4a">Menor que 4A</Case>
            <Case value="varies">Varia</Case>
            <Default>Regular</Default>
          </Switch>
        </td>
      </tr>
      
      <tr>
        <td>Overclocks</td>
        <td>
          <Switch test="oc">
            <Case value="perfect">Perfeito</Case>
            <Case value="unique">Único</Case>
            <Case value="none">Nenhum</Case>
            <Case value="mixed">Misto</Case>
            <Case value="varies">Varia</Case>
            <Default>Imperfeito</Default>
          </Switch>
        </td>
      </tr>
      
      <tr>
        <td>Manutenção</td>
        <td>
          <Switch test="reqMaintenance">
            <Case value>Precisa de Manutenção</Case>
            <Default>Não Precisa de Manutenção</Default>
          </Switch>
        </td>
      </tr>
      
      <tr>
        <td>Poluição</td>
        <td>
          <If test="pollution">
            Produz &r<Param name="pollution"/>&r gibbl/s de poluição
            <Switch test="reqMuffler">
              <Case value>, e requer Válvula Silenciadora</Case>
              <Default></Default>
            </Switch>
            <Else>Não produz poluição</Else>
          </If>
        </td>
      </tr>
    </tbody>
  </table>
</IncludeOnly>