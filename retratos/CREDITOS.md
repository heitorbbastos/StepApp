# Retratos dos professores: fontes e licenças

Há dois conjuntos, os dois renderizados fora do app (768×768, fundo transparente). A página só usa as imagens
`retratos/<materia>.webp`: trocar um arquivo troca o retrato, sem mexer em código.

1. **Em uso (`retratos/<materia>.webp`)**: bustos modelados em código, cena `scripts/retratos27/busto.html`.
   Gerar de novo: `node scripts/gerar_retratos27.mjs --codigo`.
2. **Alternativa (`retratos/alternativa-kenney/<materia>.webp`)**: personagens prontos em domínio público (Kenney),
   com roupa recolorida e acessórios, cena `scripts/retratos27/busto-glb.html`.
   Gerar de novo: `node scripts/gerar_retratos27.mjs --saida=app/demos/retratos/alternativa-kenney`.
   Para adotar: copiar os oito arquivos dessa pasta por cima dos de `retratos/`.

| O quê | Fonte | Autor | Licença |
|---|---|---|---|
| Personagens (corpo, cabeça, cabelo, óculos de dois deles, quepe do Mestre Pincel) | Mini Characters 2.0, https://kenney.nl/assets/mini-characters | Kenney (www.kenney.nl) | CC0 1.0 (domínio público; crédito opcional) |
| Luz de ambiente (HDRI "Studio Small 08", reduzido a 128×64) | https://polyhaven.com/a/studio_small_08 | Sergej Majboroda / Poly Haven | CC0 1.0 |
| Carregador de modelos `GLTFLoader.js` e `BufferGeometryUtils.js` (three.js r160, em `app/lib/three-addons/`) | https://github.com/mrdoob/three.js | autores do three.js | MIT |
| Acessórios (óculos da Dona Letra e do Professor Ábaco, livro, gravata, raio, relógio, quepe da Capitã, placa "HI!", pincel, faixa e apito) e as cores das roupas | feitos neste projeto, em código | StepQuest | do projeto |

Modelo usado em cada professor no conjunto alternativo (arquivo `character-<nome>.glb` do pacote, em `scripts/retratos27/modelos/kenney-mini/`):

| Matéria | Professor | Modelo | O que mudou |
|---|---|---|---|
| Português | Dona Letra | female-b | cabelo grisalho, roupa rosa, óculos e livro |
| Matemática | Professor Ábaco | male-b | barba grisalha, roupa azul, óculos e gravata-borboleta |
| Ciências | Professor Volt | male-e | cabelo loiro, camisa roxa, raio no jaleco |
| História | Professor Cronos | male-d | terno ocre, cabelo castanho, relógio de bolso |
| Geografia | Capitã Bússola | female-e | roupa verde, quepe de capitã |
| Inglês | Teacher Joy | female-c | cabelo escuro, roupa laranja, placa "HI!" |
| Artes | Mestre Pincel | male-c | quepe e roupa magenta, camisa clara, pincel |
| Ed. Física | Treinador Turbo | male-a | camiseta verde, faixa na testa e apito |

A licença do pacote está em `scripts/retratos27/modelos/kenney-mini/License.txt`.
Os bustos do conjunto em uso não têm modelo de terceiros: só a luz de ambiente (Poly Haven, acima).
