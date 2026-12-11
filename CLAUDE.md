# Regras do projeto Canetando (canal de futebol no YouTube)

## Estilo validado e acervo (obrigatório)
- **Antes de qualquer edição, capa ou título**, consulte a biblioteca e siga o estilo validado. Use a skill `edicao-canetando` (`.claude/skills/edicao-canetando/SKILL.md`).
- O estilo aprovado pelo usuário está em `cerebro-futebol/0-estilo-validado/ESTILO-CANETANDO.md`; capas em `CAPAS.md`; roteiro em `ROTEIRO.md`. Eles valem acima do resto de `cerebro-futebol/`.
- **Procure o material no acervo** (`cerebro-futebol/6-acervo/`, índice `acervo.json`, miniaturas em `folhas/`) antes de pedir ao usuário.
- Vídeo novo: `python3 cerebro-futebol/7-motor/novo_projeto.py <nome>` (motor em `cerebro-futebol/7-motor/`).
- **Depois de cada vídeo ou capa, guarde tudo no acervo**:
  - o quê: fotos, PNGs, escudos, logos, trechos de vídeo usados, capas, roteiro e narração;
  - como: `python3 cerebro-futebol/7-motor/ferramentas/guardar.py`;
  - registre o que foi aprovado ou reprovado em `ESTILO-CANETANDO.md`.

## Biblioteca de referência: `cerebro-futebol/`
Montada a partir dos vídeos de referência de edição de futebol (lances, tática, documentário, vídeos longos com apresentador).
- Comece por `cerebro-futebol/LEIA-PRIMEIRO.md`.
- Códigos FMT/TXT/COR/GFX/CENA/MOV/TR/EXP/SOM/SFX/GAN/EST/RET em `cerebro-futebol/indice.json`.

## Regras fixas
- Nunca remova, corte ou tape marca d'água de outro canal.
- Não invente fatos nem citações. Use "segundo a imprensa..." no que não está confirmado.
- Vídeos de fonte inteiros e renders finais grandes não vão para o git (limite de 100 MB por arquivo). O vídeo final fica nas Releases do repositório.
