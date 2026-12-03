# meu-perfumista

Coleção de perfumes lida pela skill da Alexa **"meu perfumista"**, que recomenda o perfume do dia conforme o clima de Jundiaí e a ocasião.

O arquivo `colecao.json` é a fonte da lista. Cada perfume tem:

- `n`: nome
- `lo` / `hi`: faixa ideal de temperatura (°C)
- `hum`: quanto aguenta umidade (0 ruim, 2 ótimo)
- `dn`: força de dia e de noite (0 a 2)
- `o`: nota por ocasião (0 a 3): `dia`, `trab`, `enc`, `formal`, `festa`, `esporte`, `rest`
- `util`: utilidade geral (0 a 10)
- `sp`: borrifadas no calor e no frio
