# Metro City — pipeline de assets 3D

## Blender → GLB → Three.js

O jogo procura opcionalmente o veículo em `assets/metro-city-sports-car.glb`. Se o arquivo existir, o Three.js carrega o modelo com `GLTFLoader`; caso contrário, mantém o carro procedural como fallback.

Para preparar o modelo no Blender:
1. Modele o carro em escala real aproximada (comprimento de 4,5 unidades).
2. Deixe a origem no centro do chassi, com as rodas e a carroceria agrupadas.
3. Aplique rotação e escala (Ctrl+A → Rotation & Scale).
4. Use materiais PBR e texturas compactadas; mantenha a geometria otimizada.
5. Exporte como glTF 2.0 em formato GLB para `new-district/assets/metro-city-sports-car.glb`.
6. Garanta que a frente do veículo aponte para o eixo +Z no Three.js. Confira o modelo no navegador antes de substituir o fallback.

## Desempenho

- Prefira texturas 1K/2K para celulares.
- Use poucos materiais e malhas combinadas quando possível.
- Mantenha rodas separadas apenas se for animá-las.
- A cidade usa LOD para trocar fachadas detalhadas por volumes simples à distância.

## Licenças

A textura de asfalto usa mapas PBR CC0 do Poly Haven (asset `asphalt_01`). A física usa Rapier 3D; renderização e carregamento de modelos usam Three.js.
