Nesta página ficam os componentes organismos.

## Header
 Este componente renderiza o header da página, demonstrado por uma navbar com o logo da página

## PlanetCard 
 Este componente representa um cartão de um planeta. Ele possui quatro _props_ onde todas elas representam as informações do planeta que irá ser mostrado:

- name: nome do planeta
- population: população do planeta
- climate: clima do planeta
- terrain: terreno do planeta
- films: número de filmes do planeta

## PlanetCardLoading
 Este componente representa um cartão com um spinner representando o loading.

## PlanetInformation
 Este componente mostra todas as informações do planeta exceto o nome do planeta. Ele é representado como uma lista mostrando as informações no seguinte padrão "label" e "valor" exceto o número de filmes que aparece no final. Com isto, as _props_ que o componente possui são:

- population: população do planeta
- climate: clima do planeta
- terrain: terreno do planeta
- films: número de filmes do planeta