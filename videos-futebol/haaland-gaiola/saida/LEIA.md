# Saídas do vídeo do Haaland (nossos vídeos prontos)

- `haaland_COMPLETO_parte1.mp4` a `parte4.mp4`: o vídeo final (8:04, 1080p, −14 LUFS) dividido em 4 partes, porque o GitHub não aceita arquivo acima de 100 MB. Cada parte toca sozinha.
- Para juntar de volta sem perder qualidade:
  1. crie `lista.txt` com as linhas `file 'haaland_COMPLETO_parte1.mp4'` até `parte4`;
  2. rode `ffmpeg -f concat -safe 0 -i lista.txt -c copy haaland_gaiola_de_ouro_COMPLETO.mp4`.
- `previa_60s.mp4`, `previa_v2_colagem.mp4`, `previa_v3.mp4`: as prévias mostradas ao usuário. A v3 foi a aprovada.
