# Master List — 500 músicas mais populares de sertanejo raiz / modão

Lista-mestra para o projeto de playlists Christian Safe de Renato. Objetivo: avaliar pelo menos as 500 músicas mais famosas/boas do tema, usando popularidade no Spotify como critério de ordenação, em vez de escolher clássicos à mão.

## Como foi montada (metodologia)

- **Fonte de popularidade:** o CLI do Spotify (`spotify-api`) não devolve número de plays nem endpoint de recomendações. Usados como proxy, nesta ordem:
  1. Playlists editoriais do Spotify: *Clássicos Sertanejos* (50 faixas), *Sertanejo Raiz* (50), *Modão Sertanejo* (70).
  2. Playlists de usuários mais bem ranqueadas na busca por “sertanejo raiz” e “modão sertanejo”: MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (132), MODÃO SERTANEJO ANTIGO - MAIS TOCADAS (100), MODÃO RAÍZ / SÓ ANTIGAS (1.600), Sertanejo Antigo - Melhores Modão Anos 70-2000 (200), MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2) (100), SÓ MODÃO RAIZ - AS MAIS TOCADAS (132), MODÃO SERTANEJO ANTIGO RAIZ (489), MODÃO DE VIOLA, CHURRASCO E CACHAÇA (71).
  3. Top Tracks de 17 artistas principais (10 por artista): Tonico & Tinoco, Tião Carreiro & Pardinho, Sérgio Reis, Almir Sater, Chitãozinho & Xororó, Trio Parada Dura, Luiz Gonzaga, Cascatinha & Inhana, João Mineiro & Marciano, Milionário & José Rico, Leandro & Leonardo, Zezé Di Camargo & Luciano, Bruno & Marrone, Daniel, Inezita Barroso, Rolando Boldrin, Pedro Bento & Zé da Estrada. As páginas de artista trazem o número de plays de cada Top Track no subtítulo — essa foi a única fonte de play counts.
- **Paginação:** cada playlist foi percorrida até o fim via `experience --id` + `next-page --url` (10 faixas por página). Total bruto coletado: 2.994 faixas de playlists + Top Tracks de artistas.
- **Deduplicação:** por título normalizado (sem acentos/maiúsculas, versões ao vivo e de estúdio fundidas). Quando o mesmo título apareceu com artistas diferentes, ficou a versão mais popular (mais fontes, depois mais plays) e as outras versões são contadas na coluna “versões”. Total único após dedup por título+artista: 2.112; após colapsar por título: 1.734 títulos novos (excluindo 15 pot-pourris) + 40 títulos já na playlist.
- **Ranking:** 1º) em quantas fontes a música aparece; 2º) número de plays (quando conhecido via Top Tracks); 3º) melhor posição numa playlist. Ou seja: o topo da lista são músicas que aparecem em muitas playlists populares; a cauda (a partir de ~#380) é de músicas que apareceram em uma só fonte.
- **Excluídos desta lista:** medleys/pot-pourris (não dá para avaliar a letra de um pacote de músicas como se fosse uma só) — 15 registros. E as 66 músicas que já estão na playlist “Modão Sertanejo - Christian Safe” foram retiradas da contagem de 500 (ver seção de sobreposição abaixo).
- **Limitações honestas:** (a) o CLI não dá plays das faixas dentro de playlists, só dos Top Tracks de artista — por isso só 77 das 500 têm play count conhecido; (b) playlists de usuário gigantes (ex.: 1.600 faixas) incluem algum sertanejo universitário/contemporâneo misturado ao raiz — a checagem de letra posterior vai filtrar o que não for modão raiz; (c) títulos genéricos (“Saudade”, “Princesa”) podem ser músicas diferentes com o mesmo nome — a versão listada é a mais popular; (d) algumas páginas de artista falharam intermitentemente (Chitãozinho & Xororó, Milionário & José Rico, Leandro & Leonardo, Zezé Di Camargo & Luciano, Bruno & Marrone devolveram 0–2 Top Tracks em vez de 10) — o ranking não depende só delas, pois essas músicas também aparecem nas playlists.

## Totais

- **Únicas coletadas (título+artista):** 2112
- **Novas (fora da playlist atual):** 2032 registros; 1734 títulos distintos após colapsar por título
- **Nesta lista-mestra:** 500 músicas novas (ranks 1–500)
- **Sobreposição com a playlist atual (66 faixas):** 40 dos 66 títulos apareceram nestas fontes (80 registros título+artista). Os outros 26 títulos da playlist não apareceram em nenhuma fonte coletada.

### Títulos da playlist atual que apareceram nas fontes (já avaliados — não contam nos 500)

- A Morte do Vaqueiro
- A Vida do Viajante
- A Volta do Boiadeiro
- Amor de Violeiro
- As Andorinhas
- Asa Branca
- Avião das Nove
- Boiadeiro Errante
- Caminheiro
- Cana Verde
- Castelo de Amor
- Cavalo Preto
- Chalana
- Chico Mineiro
- Chora Viola
- Comitiva Esperança
- Cuitelinho
- Deus e Eu no Sertão
- Evidências
- Fogão de Lenha
- Luar do Sertão
- Menino da Porteira
- Meu Primeiro Amor
- Meu Reino Encantado
- Moreninha Linda
- Mágoa de Boiadeiro
- O Carro e a Faculdade
- Princesa
- Página de Amigos
- Se Deus Me Ouvisse
- Seu Amor Ainda É Tudo
- Sonhei com Você
- Telefone Mudo
- Tocando em Frente
- Trem do Pantanal
- Tristeza do Jeca
- Um Homem Quando Ama
- Vaca Estrela e Boi Fubá
- Vivendo Aqui no Mato
- Índia

### Títulos da playlist atual que NÃO apareceram em nenhuma fonte coletada

- A Feira de Caruaru
- A Volta da Asa Branca
- Adeus Morena Adeus
- Adeus Moçada
- Antiga Viola
- Artista de Circo
- Assum Preto
- Beira Mar
- Coração Sofredor
- Coração de Papel
- Eu e a Lua
- Festa na Roça
- Lampião de Gás
- Meu Disfarce
- Nascemos Pra Cantar
- Olha pro Céu
- Percorrendo Meu Brasil
- Respeita Januário
- Riacho do Navio
- Rio Grande
- Saudade Barbaridade
- Saudades de Ouro Preto
- Súplica Cearense
- Vai Com Deus
- Vide Vida Marvada
- Viola Cabocla

## Lista-mestra — 500 músicas a avaliar

Formato: `rank. Título — Artista | spotify:track:… | fontes: N | plays: X (quando conhecido) | fontes: …`

1. Panela Velha — Sérgio Reis | `spotify:track:6G6MXnr3rJgCKajN1Zj5iu` | fontes: 11 | plays: 49.327.039 | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; Top Tracks: Sérgio Reis
2. Vontade Dividida — Trio Parada Dura | `spotify:track:2aeI75VwW5B9Oc6JaoxIqS` | fontes: 10 | plays: 18.778.188 | versões: 3 | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; Top Tracks: Trio Parada Dura
3. Tentei Te Esquecer — Matogrosso & Mathias | `spotify:track:18E6paMytIBcqcbAaQugV0` | fontes: 10 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
4. Dormi Na Praça — Bruno & Marrone, Chitãozinho & Xororó | `spotify:track:0lqth62FJY6QobobChvnzB` | fontes: 10 | plays: — | versões: 3 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS
5. Você Vai Ver — Zezé Di Camargo & Luciano | `spotify:track:0jwGxgupGo2ovlU5eonF9D` | fontes: 10 | plays: — | versões: 4 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Modão Sertanejo (editorial)
6. Vestido De Seda — Teodoro & Sampaio | `spotify:track:3KhqCh8U9dGfrsV84zPDIM` | fontes: 9 | plays: — | versões: 3 | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO DE VIOLA, CHURRASCO E CACHAÇA
7. Sinônimos — Chitãozinho & Xororó, Zé Ramalho | `spotify:track:5wn7dRsPFOd236GySyJqLx` | fontes: 9 | plays: — | versões: 3 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Modão Sertanejo (editorial)
8. Estrada da vida — Milionário & José Rico | `spotify:track:0AVnmXyJebkGoLXuX1RTv8` | fontes: 9 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
9. Minha estrela perdida — João Paulo & Daniel | `spotify:track:64IoCBNUVxYz87Q0uTttcq` | fontes: 9 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
10. Ainda Ontem Chorei De Saudade — João Mineiro & Marciano | `spotify:track:0EQO7Ks1RBHmopLLOYQJJN` | fontes: 9 | plays: — | versões: 3 | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
11. Fuscão Preto — Trio Parada Dura | `spotify:track:5U3sIZcPxTYm8c1vC8EmNP` | fontes: 8 | plays: 32.459.036 | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Trio Parada Dura; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
12. FIO DE CABELO — Chitãozinho & Xororó | `spotify:track:3jnRqM7wAnYbU7PzNnDQpw` | fontes: 8 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS
13. Canarinho Prisioneiro — Chico Rey & Paraná | `spotify:track:5lPQqltp3XtnudcdQWAnzG` | fontes: 8 | plays: — | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
14. A Carta — Milionário & José Rico | `spotify:track:1PTBbnSRRIwNbeT9pRbrot` | fontes: 8 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; Sertanejo Raiz (editorial)
15. Pão de Mel — Zezé Di Camargo & Luciano | `spotify:track:4NfBpnDF6JfNqjUTbyOqzV` | fontes: 8 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
16. Rumo à Goiânia — Leandro & Leonardo | `spotify:track:6ukkBRSCEvxf4vNb4V4UZN` | fontes: 8 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS
17. Cada Volta é um Recomeço — Zezé Di Camargo & Luciano | `spotify:track:4bLKAILhGQBzhUfhJGfvXW` | fontes: 8 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
18. Se For Passar Em Goiânia — Trio Parada Dura | `spotify:track:2203KCpJRL7R1wvUzp0MhH` | fontes: 7 | plays: 83.086.774 | versões: 2 | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Trio Parada Dura
19. Rei do Gado — Sérgio Reis | `spotify:track:5unsmk1STCNVorMmlo0kdS` | fontes: 7 | plays: 13.471.461 | versões: 4 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Sérgio Reis; MODÃO RAÍZ / SÓ ANTIGAS
20. Irmão da Lua, Amigo das Estrelas — Zezé Di Camargo & Luciano | `spotify:track:1PW3LjmxJqVoQ9nmdbxF9f` | fontes: 7 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial); MODÃO DE VIOLA, CHURRASCO E CACHAÇA
21. Boate Azul — Bruno & Marrone | `spotify:track:4Z20Nlp53CuArdsy0VbeTb` | fontes: 7 | plays: — | versões: 4 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
22. Um Sonhador — Leandro & Leonardo | `spotify:track:5EriY3YrCoBBAtwLUofFNK` | fontes: 7 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
23. É o Amor — Zezé Di Camargo & Luciano | `spotify:track:3oMk1VNl1N7dgibHwHw1j2` | fontes: 7 | plays: — | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
24. A loira do carro branco — João Paulo & Daniel | `spotify:track:7mZJVL0Via7JMUOwivpYvv` | fontes: 7 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO RAÍZ / SÓ ANTIGAS
25. Cheiro de shampoo — Chrystian & Ralf | `spotify:track:654FmUysAr35WKiCbWBsoq` | fontes: 7 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
26. Volta Pra Mim — Chico Rey & Paraná | `spotify:track:6GglEvEfa8bRE74QS8XQuF` | fontes: 7 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
27. Ela Chorou De Amor — Gino & Geno | `spotify:track:1vxcMpdio5ovbnXZ8H2OTR` | fontes: 7 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
28. Frio da Madrugada — Rionegro & Solimões | `spotify:track:7H9omP9EzK0Rp1X4HSihdi` | fontes: 7 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Modão Sertanejo (editorial)
29. Olhos de Luar — Chrystian & Ralf | `spotify:track:5ydHCy6iMr7w30SzRnM6C4` | fontes: 7 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
30. Blusa Vermelha — Trio Parada Dura | `spotify:track:6eAhzB3rixDRBNBUMBazwd` | fontes: 6 | plays: 11.409.716 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Trio Parada Dura
31. Não aprendi a dizer adeus — Leandro & Leonardo | `spotify:track:5KKcJxE4dMvrOuS2RuBt6x` | fontes: 6 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
32. Estrelinha — Di Paullo & Paulino, Marília Mendonça | `spotify:track:6WjH1TQt2j2LhgJzWhEYuC` | fontes: 6 | plays: — | Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
33. Ela É Demais — Rick & Renner | `spotify:track:3T07vZgzWFs953T7F3XSsv` | fontes: 6 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
34. Sem Medo de Ser Feliz — Zezé Di Camargo & Luciano | `spotify:track:3u3G8q8xzUv3ujZ59DLKzU` | fontes: 6 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
35. Saudade — Eduardo Costa | `spotify:track:7DLOumYMV9ytWUzpomdXD5` | fontes: 6 | plays: — | versões: 8 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Modão Sertanejo (editorial)
36. Deixaria Tudo (Dejaria Todo) — Leonardo | `spotify:track:4FvvzH8yphW0YoR0vyFX2s` | fontes: 6 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
37. A Gente Se Entrega — Rionegro & Solimões | `spotify:track:55r2SmiZJvUchh7p4V67nl` | fontes: 6 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
38. No Dia em Que Eu Saí de Casa — Zezé Di Camargo & Luciano | `spotify:track:3TPVkq85S5r0EoXZHn5zxU` | fontes: 6 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
39. Será Que Foi Saudade? — Zezé Di Camargo & Luciano | `spotify:track:3jxrrBr3Emah0Ku4tEL9Jz` | fontes: 6 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial)
40. Não olhe assim — Leandro & Leonardo | `spotify:track:1vkiIBhTNtCZhN4ZEYCgYI` | fontes: 6 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
41. Amor de Carnaval — Bruno & Marrone | `spotify:track:3pANwjrypucSkTOQdSFbEK` | fontes: 6 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
42. Agenda rabiscada — Milionário & José Rico | `spotify:track:7ayUFKiOyiiZBoQSoJOQhz` | fontes: 6 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
43. Franguinho na Panela — Lourenco & Lourival | `spotify:track:5AIcvmz8bKb9jAUeSMqoFj` | fontes: 6 | plays: — | versões: 3 | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
44. Nóis Enverga Mas Não Quebra — Gino & Geno | `spotify:track:053v0WekNUSAqrLY76JFlh` | fontes: 6 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
45. Dois Corações e uma História — Zezé Di Camargo & Luciano | `spotify:track:51GiziOmGZ743eafG6ELFd` | fontes: 6 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
46. Estou Apaixonado — Daniel | `spotify:track:1aAA1WZxMcRqmRWjGBPSVE` | fontes: 5 | plays: 66.525.129 | versões: 4 | Clássicos Sertanejos (editorial); Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Daniel
47. Só dá você na minha vida — Daniel | `spotify:track:0jExP1wDFT3GFRrCXpehRV` | fontes: 5 | plays: 50.220.625 | versões: 4 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Daniel; Modão Sertanejo (editorial)
48. Cabecinha No Ombro — Almir Sater | `spotify:track:2Sgs7KY0hVmD5AvuA57GMb` | fontes: 5 | plays: 24.966.445 | versões: 2 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Top Tracks: Almir Sater; MODÃO SERTANEJO ANTIGO RAIZ
49. Romaria — Sérgio Reis | `spotify:track:1lDdfiSbf8QRWvQKBKh2TK` | fontes: 5 | plays: 23.889.316 | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Sérgio Reis
50. Disparada — Daniel | `spotify:track:5JoTJC3OLIdiGv5IowuLGK` | fontes: 5 | plays: 23.320.473 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Daniel
51. Proposta — César Menotti & Fabiano, Rionegro & Solimões | `spotify:track:6Dyhfli7L4Wov8xe9VGpPg` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS; Modão Sertanejo (editorial)
52. Saudade de minha terra — Milionário & José Rico | `spotify:track:60fqKPblKlAqKgKQiEKY8P` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO SERTANEJO ANTIGO RAIZ
53. Boi soberano — Tião Carreiro & Pardinho | `spotify:track:2P5mqpbcyDtAYrWTbF9xjg` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Sertanejo Raiz (editorial)
54. O Grande Amor da Minha Vida (Convite de Casamento) — Gian & Giovani | `spotify:track:7xk1Cm7f9gVYUdbAnwoFpy` | fontes: 5 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
55. Sessenta dias apaixonado — Milionário & José Rico | `spotify:track:5sU9upZJaI7Tb5MEdhkYGT` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
56. Vida Vazia — Bruno & Marrone | `spotify:track:6cXfVLlxp3ahOSCmV1V3AW` | fontes: 5 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
57. No Rancho Fundo — Chitãozinho & Xororó | `spotify:track:4TSLtlindV18pA6vfwwm9Z` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
58. Majestade O Sabiá — Roberta Miranda, Chitãozinho & Xororó | `spotify:track:4uUs057018O9QWY8dkS60U` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
59. Decida — Milionário & José Rico | `spotify:track:1qW32IDMzzfYBxcVLeRgta` | fontes: 5 | plays: — | Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
60. Amargurado — João Mulato e Douradinho | `spotify:track:4A4pXcEpwM8y4XmUVs87o2` | fontes: 5 | plays: — | versões: 2 | Sertanejo Raiz (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
61. Dona do Meu Destino — Zé Henrique & Gabriel | `spotify:track:6arLlGRa8aVSUIm6uT0unT` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
62. Nos bares da cidade — Rick & Renner | `spotify:track:5qslhzCZvSUYNPQ4lAU0mz` | fontes: 5 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
63. Pagode em Brasília — Tião Carreiro & Pardinho | `spotify:track:3xyXfeL1jGtDugtFsZ33au` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
64. Peão Apaixonado — Rionegro & Solimões | `spotify:track:14nwT6BXI9a44fPw45tMuf` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
65. Como Um Anjo — César Menotti & Fabiano | `spotify:track:32om6EOATJqbfWxCNMSrVj` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
66. Amor de Primavera — Di Paullo & Paulino | `spotify:track:3aZ6jrtcymXdp6NpHl3dAt` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
67. Pense em mim — Leandro & Leonardo | `spotify:track:4ssp6JVBVnlHTjMPSl7uLD` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
68. Na Sola Da Bota — Rionegro & Solimões | `spotify:track:1lcGmOKmp8xUeH3JC0qPks` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
69. Se Eu Não Puder Te Esquecer — João Mineiro & Marciano | `spotify:track:4S127DHUPZeO80kp2vWwRK` | fontes: 5 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial)
70. O Ipê e o Prisioneiro — Liu & Léu | `spotify:track:0LcYtGJ6ecR1h0RE287EJZ` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
71. Faz Mais uma Vez Comigo — Zezé Di Camargo & Luciano | `spotify:track:2dYdLgv0OwvTxij057XRrT` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
72. Coração Está em Pedaços — Zezé Di Camargo & Luciano | `spotify:track:19rlBaW5ew5AEayQqHM10s` | fontes: 5 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
73. Colcha De Retalhos — Chitãozinho & Xororó, Leandro, Leonardo | `spotify:track:6JecRcfUHZHdBLlBA8wd1t` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial)
74. Solidão — Leandro & Leonardo | `spotify:track:356EdtEla5cmoirtihTfMF` | fontes: 5 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Antigo - Melhores Modão Anos 70-2000
75. De São Paulo a Belém — Rionegro & Solimões | `spotify:track:5itUk6bF0BBngidKzOkgYY` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
76. Frente a Frente — Matogrosso & Mathias | `spotify:track:0r5vYoEqDM7GGwAVvRVSDp` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
77. Você Não Sabe Amar — Chico Rey & Paraná | `spotify:track:62qP3AiT3STKFCTXr9ueFc` | fontes: 5 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
78. De igual pra igual — Matogrosso & Mathias | `spotify:track:2qNxisIZNEj1AAMlKpy5T6` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
79. Tá Com Raiva de Mim — Chico Rey & Paraná | `spotify:track:3KtFWbEXDBiNK1RZH69y72` | fontes: 5 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
80. Jeito De Mato — Almir Sater | `spotify:track:69Ui5HCL3ckbnnwtnZoGRo` | fontes: 4 | plays: 56.405.424 | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Almir Sater
81. Poeira Da Estrada/Dia De Visita/Fazenda São Francisco (maior Proeza) — Daniel | `spotify:track:6oM0fAcYVdIHXquqyj0cm5` | fontes: 4 | plays: 27.752.830 | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); Top Tracks: Daniel
82. Último Adeus — Trio Parada Dura | `spotify:track:72H2pX6R0SAIzVC7nSV328` | fontes: 4 | plays: 13.751.541 | versões: 3 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Trio Parada Dura; Sertanejo Raiz (editorial)
83. A Saudade É uma Estrada Longa — Almir Sater | `spotify:track:37u6qf6S0ID7NqibV1cWWd` | fontes: 4 | plays: 13.148.524 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Almir Sater
84. Cabocla Tereza — Tonico e Tinoco | `spotify:track:4ABUIXNvdVhrKB4Z3gXQet` | fontes: 4 | plays: 7.264.113 | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Tonico e Tinoco; Sertanejo Raiz (editorial)
85. Quem Será Seu Outro Amor — Chico Rey, Paraná | `spotify:track:19YCKoLzlSsufpwXvphNI5` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
86. Liguei Pra Dizer Que Te Amo — Alan e Aladim | `spotify:track:3r4O3xQSldBvZoUPyWPeUj` | fontes: 4 | plays: — | versões: 3 | Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
87. Azul — Edson & Hudson | `spotify:track:6c63XoLOW95ZK6J4vtDY2X` | fontes: 4 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
88. Entre tapas e beijos — Leandro & Leonardo | `spotify:track:4mmT6sp7Oo2S9YG1egKxvk` | fontes: 4 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
89. Pra Não Pensar em Você — Zezé Di Camargo & Luciano | `spotify:track:06mJICPD91PUTdS08mH1If` | fontes: 4 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
90. Assino Com X — Gilberto e Gilmar | `spotify:track:0KLFLf51RleTfm6caSJYF0` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
91. Pescaria — Gino & Geno | `spotify:track:5JJeTOeP6K6HuA0IDzoD53` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
92. Sonho de um caminhoneiro — Milionário & José Rico | `spotify:track:3U1mBVPV0xZcbFyzMEJ8Gj` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
93. Saco De Ouro — Chitãozinho & Xororó | `spotify:track:7Huhnnm74bfVtOXsvvmxzu` | fontes: 4 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
94. Terra Tombada — Cezar & Paulinho, Chitãozinho & Xororó | `spotify:track:23BYKSpVWcz6yPBhE6B7wm` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
95. Não Aprendi Dizer Adeus — Luana Marques & De Lukka | `spotify:track:69kFhChzqvdnbFuNHWUe9r` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS
96. Saudade da Minha Terra — Chitãozinho & Xororó | `spotify:track:4FuJdJHuaiEImmvEPHbV5z` | fontes: 4 | plays: — | versões: 3 | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS
97. 24 Horas de Amor — Matogrosso & Mathias, Agnaldo Timóteo | `spotify:track:2WhBgBppCAVTAXUKsBqMjF` | fontes: 4 | plays: — | versões: 4 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS
98. 60 Dias Apaixonado — Chitãozinho & Xororó | `spotify:track:5xPZ22H4RCcKyLZZBm95nM` | fontes: 4 | plays: — | versões: 3 | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO RAÍZ / SÓ ANTIGAS
99. Fazenda são francisco (Maior proeza) — João Paulo & Daniel | `spotify:track:2ILbwQiaxW1l40ioTBEdps` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
100. Vá pro inferno com seu amor — Milionário & José Rico | `spotify:track:3QdwNyTOQFvH3usywsg7EE` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
101. Pinga Ne Mim — Teodoro & Sampaio | `spotify:track:0vuaVFouML3pgu6STkJBYr` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
102. Dama De Vermelho - Bolero — Pedro Bento & Zé Da Estrada, Chico Rey & Paraná | `spotify:track:0b4l5GkpgbYEXwJC7Rn7zC` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
103. Clima De Rodeio — Rionegro & Solimões | `spotify:track:5PJssvaq6h9zKofkJ7PPle` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
104. Escolta De Vagalumes — Sérgio Reis e Filhos | `spotify:track:75wgzW7NT0mJ0Fln507xzG` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
105. Tô Por Aí — Rionegro & Solimões | `spotify:track:2dGUaH4baiOWZdSqPP38LI` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
106. Eu Duvido — Eduardo Costa | `spotify:track:2m9moTVqFomMlYzt2Xxjam` | fontes: 4 | plays: — | versões: 4 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
107. Menina Veneno — Zezé Di Camargo & Luciano | `spotify:track:029rq8QBShAgsi4Aq0ywwN` | fontes: 4 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Antigo - Melhores Modão Anos 70-2000
108. Poeira da estrada — João Paulo & Daniel | `spotify:track:7f1JYKL9SkvILRKZHmDxMQ` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
109. Dia de Rodeio — Leandro & Leonardo | `spotify:track:052ZfT5N5LZgDmBK4r4Qeb` | fontes: 4 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
110. Paixão Proibida / Música Incidental: Outra Vez — Teodoro & Sampaio, Ricardo Braga | `spotify:track:5r3GAIQEZ2sPhG7Po2t8nR` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
111. Fui dando porrada — Leandro & Leonardo | `spotify:track:5CWZFb5Qf5qKZm9ki3idLn` | fontes: 4 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
112. Hoje eu sei — João Paulo & Daniel | `spotify:track:3PTVJh1HZXA4i75esRva5j` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
113. Por um Minuto (Por un Minuto) — Bruno & Marrone | `spotify:track:2UDG7xlSeJ51V5PJpJGcup` | fontes: 4 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
114. Leilão - Live — César Menotti & Fabiano | `spotify:track:0A1S6tPmuqtzYdpjbCCdEg` | fontes: 4 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
115. Romântica — Rionegro & Solimões | `spotify:track:3ppfbHoqnFbOyXG0C8Hdsa` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
116. Um Degrau Na Escada — Chico Rey & Paraná | `spotify:track:0ySycbfovxwBkAZW20xZoq` | fontes: 4 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
117. Me Leva Pra Casa — Zezé Di Camargo & Luciano | `spotify:track:0u59seilVVIiqnrxZiQPCK` | fontes: 4 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
118. Couro De Boi — Trio Parada Dura | `spotify:track:1cbBf56I6IalqR7A0n8ArK` | fontes: 4 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
119. Travessia do Araguaia — Tião Carreiro & Pardinho | `spotify:track:0NYmJnxTXR0DOt3CjuE7sM` | fontes: 4 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
120. Na Hora de Amar — Gusttavo Lima | `spotify:track:5WWiWnRnJQksXlKwMuBGND` | fontes: 4 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
121. Arapuca — Victor & Leo | `spotify:track:3g3gsNJbATbiSoUg4gMoy8` | fontes: 4 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
122. Duas Vezes Você — Cezar & Paulinho, Zé Neto & Cristiano | `spotify:track:6ZIWDsM8XdctTUEoyN1EHM` | fontes: 4 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
123. Minha Serenata — Chico Rey & Paraná | `spotify:track:1UpWS8c4YB7cOGQ5nO7vWk` | fontes: 4 | plays: — | versões: 3 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
124. Só Dá Você Na Minha Vida/Adoro Amar Você — Daniel | `spotify:track:6m21BHylkeIiXOkPRYRmM2` | fontes: 3 | plays: 30.271.287 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); Top Tracks: Daniel
125. Declaração de amor — Daniel | `spotify:track:5cLcMKCTifQpy7fW43WEgy` | fontes: 3 | plays: 26.915.439 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Daniel
126. Um violeiro toca — Almir Sater | `spotify:track:2uMGASx1wGeQTCcEKgDOBl` | fontes: 3 | plays: 21.718.737 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Top Tracks: Almir Sater
127. Levando a vida — Milionário e José Rico | `spotify:track:35Sit4zluiKRPKV3QNhs76` | fontes: 3 | plays: 1.920.108 | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Milionário e José Rico
128. Minas Gerais — Rolando Boldrin | `spotify:track:2G5ryurxPm5HTePOt39ObQ` | fontes: 3 | plays: 593.818 | versões: 2 | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Top Tracks: Rolando Boldrin
129. Boiada cuiabana — Rolando Boldrin | `spotify:track:7rz4dEqqd1ZaLSwuQFPLrt` | fontes: 3 | plays: 438.564 | versões: 3 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Rolando Boldrin
130. Galopeira — Pedro Bento e Zé da Estrada | `spotify:track:6NTDcgjhHY0b1OXcURiuwO` | fontes: 3 | plays: 64.677 | versões: 2 | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Pedro Bento e Zé da Estrada
131. Filho Pródigo — César Menotti & Fabiano | `spotify:track:3Pfe5EgW5WD7cbT6hhQXG4` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Sertanejo Raiz (editorial)
132. Eu juro — Leandro & Leonardo | `spotify:track:3ISogX91Tu0JhnKWoG8Vi8` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
133. Liguei Para Dizer Que Te Amo — Chico Rey, Paraná | `spotify:track:3StuG3x4KFLCteXant3sdp` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
134. Borboletas — Victor & Leo | `spotify:track:1Go5sZ2OZeWNyskKsX2CFW` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS
135. Temporal de amor — Leandro & Leonardo | `spotify:track:72WRj9MJWiWwso9uocfoEh` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
136. Sinônimos / Pense Em Mim / É o Amor — Amigos, Chitãozinho & Xororó, Leonardo, Zezé Di Camargo & Luciano | `spotify:track:47uSaJXqUIYdgCyFzuikoW` | fontes: 3 | plays: — | Clássicos Sertanejos (editorial); Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
137. Desatino — Ronaldo Viola e João Carvalho | `spotify:track:2g3SXr3vmRwnNU3vQ8qsmc` | fontes: 3 | plays: — | versões: 4 | MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS; Modão Sertanejo (editorial)
138. Indiferença — Zezé Di Camargo & Luciano | `spotify:track:1eFfTF24edors4OJjflIBw` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); Clássicos Sertanejos (editorial)
139. Liguei Pra Dizer Que Te Amo - Acústico — Chico Rey & Paraná | `spotify:track:0qGIbwC4iIpu9CAutV4J63` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
140. Velha Porteira — Lourenco & Lourival | `spotify:track:1fKfmUmoo0NgIzFXxYh5XJ` | fontes: 3 | plays: — | versões: 2 | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
141. Inevitável — Bruno & Marrone | `spotify:track:29AKul82bBghCqz05RyjFk` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
142. Pra Mudar a Minha Vida — Zezé Di Camargo & Luciano | `spotify:track:3pqE6vzdCgfbRya2JWqflD` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
143. Ainda Ontem Chorei de Saudade / Vontade Dividida — Milionário & Marciano | `spotify:track:2V68QXKzrgPDYOqMfwbp2X` | fontes: 3 | plays: — | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
144. Te Amar Foi Ilusão — Bruno & Marrone | `spotify:track:1bIyGveMb4yix8DskMJ5cx` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
145. Brincar De Ser Feliz — Chitãozinho & Xororó | `spotify:track:2shPhoZ9Nr7F7aSOmGxPpr` | fontes: 3 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
146. Nuvem de Lágrimas — Fafá de Belém | `spotify:track:1j7BH22Nflw2b8rWzRbYZF` | fontes: 3 | plays: — | versões: 3 | Clássicos Sertanejos (editorial); MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
147. Índia (India) — Daniel | `spotify:track:4i1LVq3dwRzrOqnZYcQivc` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
148. Espinho Na Cama — Chico Rey & Paraná | `spotify:track:1SI1WaYoVtIymVQDfvjwhP` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
149. Arribada — Daniel | `spotify:track:2QXpf8OQ3YOJ6ATTTeNrOJ` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
150. Prato do Dia — Liu & Léu | `spotify:track:36j2tEnRv7ZFmWZrpmej84` | fontes: 3 | plays: — | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
151. Acidente De Amor — Gino & Geno | `spotify:track:0jE3HWRrazCWxoRT65SeUm` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
152. Bebo Pa Carai — Gino & Geno | `spotify:track:7t1hQ4cObchLFx90yihCvm` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
153. Dou a Vida por um Beijo — Zezé Di Camargo & Luciano | `spotify:track:41NgN66svKpC7YuovTlyWr` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
154. Apaixonado por Você — Gino & Geno | `spotify:track:0vP4qmuX5YgA3rI7FrAtSQ` | fontes: 3 | plays: — | versões: 5 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
155. Na hora do adeus — Matogrosso & Mathias | `spotify:track:6lXEkb1afJDm7eQ1W8pXHI` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
156. Barco De Papel — Trio Parada Dura | `spotify:track:1jFuLkrMCJFOKmlUc9lEmj` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; Clássicos Sertanejos (editorial)
157. Um Bom Perdedor (Un Buen Perdedor) — Bruno & Marrone | `spotify:track:0tpi2gdr05e47hvHNhisCR` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
158. Nem Dormindo Consigo Te Esquecer — Gian & Giovani | `spotify:track:0vZ3wHAmzRceAHLYb6Lc66` | fontes: 3 | plays: — | versões: 2 | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
159. Quem É Que Chora por Mim? — Leonardo | `spotify:track:2JdbuiH6aYP2KlcuRjnrgc` | fontes: 3 | plays: — | versões: 2 | Sertanejo Raiz (editorial); MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS
160. Vida Boa — Victor & Leo | `spotify:track:2aHjU9ctGgkFU56TLqR560` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS
161. Jeito Carinhoso — Jads & Jadson | `spotify:track:3Wg3ANt4nflhjGh6GSwerW` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
162. Pedaço de Minha Vida / 60 Dias Apaixonado — Di Paullo & Paulino | `spotify:track:7IvmntL2EMbb1vQNJrLW9j` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
163. Filho Adotivo — Sérgio Reis e Filhos | `spotify:track:7h6cvGHWXRORxr7tCDWIxU` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
164. Fogueira - Ao Vivo Em Goiânia / 2007 — Jorge & Mateus | `spotify:track:60sy2FxlFNAme44em4aFhE` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
165. Passou da Conta — Zezé Di Camargo & Luciano | `spotify:track:3If5TEenctSyERJciZQvUr` | fontes: 3 | plays: — | versões: 3 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
166. Dia de visita — João Paulo & Daniel | `spotify:track:0aGyy132EbOw2QJxvmgOga` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
167. Festa de rodeio — Leandro & Leonardo | `spotify:track:28pGDNW3oT3VtDRfVkfGLd` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
168. Horizonte azul — Leandro & Leonardo | `spotify:track:0qfPXjoZvYULUKuZAaT1fe` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
169. Diz Pro Meu Olhar — Zezé Di Camargo & Luciano | `spotify:track:5UvlyjZq2zWsjE4jGaErqb` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
170. Talismã / Temporal de Amor / Solidão (feat. Gusttavo Lima) — Leonardo, Gusttavo Lima | `spotify:track:62B4RNs7GDFy70CJNYHgv5` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
171. Te Amo Demais — Marília Mendonça | `spotify:track:4xxeEWGQNFQ6qehlnev5LS` | fontes: 3 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
172. Quando Um Grande Amor Se Faz — Cleiton E Camargo | `spotify:track:7dJUU8lLD3MaiGeZPF9Y9Q` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
173. Nova York — Chrystian & Ralf | `spotify:track:5y8h8q7A5VhFegTMmHaeIu` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
174. Esperando Na Janela — César Menotti & Fabiano | `spotify:track:3BxtEB84w1li2OOpDgRvJt` | fontes: 3 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
175. Quebradas da Noite — Chrystian & Ralf | `spotify:track:7FX1Ir0sobFkK6TI8gVT7j` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
176. Morena Bonita — Gino & Geno | `spotify:track:2DwlVb1jaTEXpopSQfQmMp` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
177. Deixa — Bruno & Marrone | `spotify:track:0DLYjDPVWZQ4PBOggaxiKy` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); SÓ MODÃO RAIZ - AS MAIS TOCADAS
178. Pior é Te Perder — Zezé Di Camargo & Luciano | `spotify:track:6yRIS09MGrlWSOe2aMPT5O` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
179. Feito Eu — Eduardo Costa | `spotify:track:1i1f73mc2KtuXq3qAuReJo` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS; MODÃO SERTANEJO ANTIGO RAIZ
180. Laço Aberto — Althaír & Alexandre | `spotify:track:31Byp9vA9JC7a3gaOrax4b` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
181. Diamante Bruto — Jads & Jadson | `spotify:track:0yE4NQK0nZr94t0XnRWhCP` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
182. É Disso Que o Velho Gosta — Sérgio Reis | `spotify:track:64uuDPomhONzndYiMbhuZc` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000; SÓ MODÃO RAIZ - AS MAIS TOCADAS
183. Talismã — Leandro & Leonardo | `spotify:track:7b9ad8WRtT0EgsTHrn7YZZ` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
184. Seresteiro das Noites — Amado Batista | `spotify:track:4QqDGFPT83vItfFd7v38Y8` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
185. Saudade Bandida — Zezé Di Camargo & Luciano | `spotify:track:0IjWfBvhzLtJiFvJwGb1RT` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
186. É mentira dela — Teodoro & Sampaio | `spotify:track:56td57avCCGXZgdQWBZX4V` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
187. Casaco Verde — Teodoro & Sampaio | `spotify:track:3XLPGv0Jlh2Aisr0lCH10X` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
188. Tempo Ao Tempo / A Noite do Nosso Amor — Di Paullo & Paulino | `spotify:track:74A7isjfrXc7X7DTKhHyX4` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
189. Taça De Pranto — Gian & Giovani | `spotify:track:5UrEIAv3VMVtM83jqt8bcZ` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
190. Toma Juízo — Zezé Di Camargo & Luciano | `spotify:track:1W7kVh5JdpMzxXAr3moPV5` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
191. Caipira — Chitãozinho & Xororó | `spotify:track:6DkBCYkJW2hMahel7CK8CD` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
192. No Mesmo Lugar (Coisa Estranha) — João Mineiro & Marciano | `spotify:track:0VvufukTBuesjDHnjkFYfM` | fontes: 3 | plays: — | versões: 3 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
193. Mexe mexe — Leandro & Leonardo | `spotify:track:6IQiGf6mnAh8R0ymU8aG98` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
194. Mulher maravilha — Duduca & Dalvan | `spotify:track:35wrYyA8UwP4fqEO6XwLeP` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
195. Morto de Saudade Sua — Cezar & Paulinho, Zé Felipe | `spotify:track:4564TlXwiccDJBLHTytD4m` | fontes: 3 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
196. Crises De Amor — João Mineiro & Marciano | `spotify:track:4vIFUVjQVCwnVQLRebRbQe` | fontes: 3 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
197. Ela tem o dom de me fazer chorar — João Paulo & Daniel | `spotify:track:1nncRzVu4iMLDUXLkGuF8s` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
198. Caso Marcado — César Menotti & Fabiano | `spotify:track:2Mr1LHSO6z7gbqQqh02bq5` | fontes: 3 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
199. A Ferro e Fogo — Zezé Di Camargo & Luciano | `spotify:track:4XQdfC05SOGjriwltbh0aO` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
200. Desculpe, mas eu vou chorar — Leandro & Leonardo | `spotify:track:5ezUietQK9NCu6Wf5W8fzm` | fontes: 3 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
201. Aceita Que Dói Menos — Trio Parada Dura | `spotify:track:7451yltqXMtr1kBT558B3M` | fontes: 2 | plays: 35.701.993 | versões: 2 | Top Tracks: Trio Parada Dura; MODÃO SERTANEJO ANTIGO RAIZ
202. Vem Morena — Luiz Gonzaga | `spotify:track:2SZWtoroRuSM60jzsXqVc9` | fontes: 2 | plays: 26.915.951 | versões: 2 | Top Tracks: Luiz Gonzaga; MODÃO SERTANEJO ANTIGO RAIZ
203. Meu reino encantado (Participação especial de José Camillo) — Daniel | `spotify:track:1zG8GtQ2xSNFvqz2eIfH1j` | fontes: 2 | plays: 22.056.821 | versões: 2 | Top Tracks: Daniel; MODÃO RAÍZ / SÓ ANTIGAS
204. Adoro amar você — Daniel | `spotify:track:4NW350cZTs9B3jBnsEe18H` | fontes: 2 | plays: 20.888.511 | MODÃO SERTANEJO ANTIGO RAIZ; Top Tracks: Daniel
205. Viola De Ouro — Tonico e Tinoco | `spotify:track:1uUy4cB10ORkMFFzysZoTn` | fontes: 2 | plays: 6.470.729 | MODÃO RAÍZ / SÓ ANTIGAS; Top Tracks: Tonico e Tinoco
206. Canoeiro — Tonico e Tinoco | `spotify:track:7iabCxVh90sZMvVIPPyDq2` | fontes: 2 | plays: 6.123.980 | versões: 2 | Top Tracks: Tonico e Tinoco; MODÃO RAÍZ / SÓ ANTIGAS
207. Todas as Manhãs — Sérgio Reis | `spotify:track:3pXfOGoeb59YP3zkvpcXZp` | fontes: 2 | plays: 5.057.750 | versões: 2 | Top Tracks: Sérgio Reis; MODÃO RAÍZ / SÓ ANTIGAS
208. Besta Ruana — Tonico e Tinoco | `spotify:track:3OI1ZkNC3eqPD4wDcCbNmd` | fontes: 2 | plays: 3.702.257 | MODÃO RAÍZ / SÓ ANTIGAS; Top Tracks: Tonico e Tinoco
209. Moda da Mula Preta — Rolando Boldrin | `spotify:track:6J0TVbs3J2taj5pCHgXTVn` | fontes: 2 | plays: 2.443.895 | versões: 3 | Top Tracks: Rolando Boldrin; MODÃO RAÍZ / SÓ ANTIGAS
210. Os Três Boiadeiros — Pedro Bento e Zé da Estrada | `spotify:track:5SVMFpL8yTozmjisEltG73` | fontes: 2 | plays: 154.917 | versões: 2 | Top Tracks: Pedro Bento e Zé da Estrada; MODÃO RAÍZ / SÓ ANTIGAS
211. O Cheiro da Maçã — Leandro e Leonardo | `spotify:track:3Bjm0oaEqvFg45EorhMdTf` | fontes: 2 | plays: 75.709 | versões: 2 | Top Tracks: Leandro e Leonardo; MODÃO RAÍZ / SÓ ANTIGAS
212. Boneca Cobiçada — Pedro Bento e Zé da Estrada | `spotify:track:6AQO8xiznIHRKjcwak7Fpw` | fontes: 2 | plays: 48.807 | versões: 2 | Top Tracks: Pedro Bento e Zé da Estrada; MODÃO SERTANEJO ANTIGO RAIZ
213. Pagode — Tião Carreiro e Pardinho | `spotify:track:0OKLkaFGpmHVKMQCVcULmb` | fontes: 2 | plays: 3.986 | versões: 2 | Top Tracks: Tião Carreiro e Pardinho; MODÃO SERTANEJO ANTIGO RAIZ
214. Passe Livre — Teodoro & Sampaio, César Menotti & Fabiano | `spotify:track:5EgX44vNML9Kxw2XY8hVvw` | fontes: 2 | plays: — | versões: 2 | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS
215. Do Outro Lado da Cidade — Guilherme & Santiago | `spotify:track:3zQNGLtZRyaA0hv618tPGj` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
216. Tô Por Aí - Ao Vivo Em São Paulo / 2004 — Rionegro & Solimões | `spotify:track:5u2qz6UPTp3SFFKT2K766F` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
217. Coração de Pedra / Você Não Sabe Amar — Allan Coração | `spotify:track:0eBgO0RFSglT4wTHlbzaA1` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
218. Inimigo do Peito — Piunti, Michel Teló | `spotify:track:6NkmipdBFj15a3Vk7VyUgN` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
219. Pra Sempre Com Você — Jorge & Mateus | `spotify:track:2KGv51jgAz8OTjNPyRryfq` | fontes: 2 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
220. Mesa de Bar — Marcos Paulo & Marcelo, Edson & Hudson | `spotify:track:5144BjmAdiwdva2cXOO6uS` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
221. Viola Está Chorando — Jads & Jadson, Hugo & Guilherme | `spotify:track:4gZWeQCCQETiEcSAkm2mFO` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
222. Programa de Fim de Semana — Bruno & Marrone | `spotify:track:6VKmWkkTfJKwOHN19IFOxV` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
223. Lugar De Mulher — Maria Cecília & Rodolfo | `spotify:track:7c4AW2oajOF4OZ449n0Nr7` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; Sertanejo Antigo - Melhores Modão Anos 70-2000
224. Eu Era — Marcos & Belutti | `spotify:track:5hkjlU7sUcZb9wOYd1eRBE` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
225. Escravo do Amor — César Menotti & Fabiano | `spotify:track:5IQ9Q55rxOVJSyptbzrSiQ` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
226. Estrela de Ouro — Divino & Donizete, César Menotti & Fabiano | `spotify:track:16psi33vZA5WbK2rKlJcIZ` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
227. Entregador de Flor - Ao Vivo em Brasília — Diego & Victor Hugo | `spotify:track:5aMgTcyBPH90hWHhbNKTwR` | fontes: 2 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
228. Caçador de corações — Gian & Giovani | `spotify:track:0ZjdRAuMeonfAQfCLd4656` | fontes: 2 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS
229. Nada Mudou — Leonardo | `spotify:track:7hWaeUHfMnNfp4r3dwszaS` | fontes: 2 | plays: — | versões: 3 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
230. Meu Recanto, Meu Paraíso — Goiano & Paranaense | `spotify:track:0bcUxZsyjbkoQem4ectNyL` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
231. Tô Mal — Rionegro & Solimões, Henrique & Juliano | `spotify:track:1NApbVAQeSvqTEUBVO6zyK` | fontes: 2 | plays: — | versões: 2 | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
232. Quatro Semanas De Amor — Lauana Prado, ZeZé Di Camargo | `spotify:track:1kQ0VxtqpeBjXsTs05VCyE` | fontes: 2 | plays: — | versões: 2 | MODÃO DE VIOLA, CHURRASCO E CACHAÇA; Modão Sertanejo (editorial)
233. Faz de Conta — Bruno & Marrone | `spotify:track:4VFP9G3wANqvwZnXX3tUEF` | fontes: 2 | plays: — | Sertanejo Raiz (editorial); Modão Sertanejo (editorial)
234. Esse amor que me mata — Chrystian & Ralf | `spotify:track:5Iur2xKo404CCS1j2Cp34O` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
235. Uma Galera Chora — George Henrique & Rodrigo, Zé Neto & Cristiano | `spotify:track:0bvdqwiezOc6XAJIcyDurq` | fontes: 2 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
236. Olha amor — Gian & Giovani | `spotify:track:5YmRzFeIrp1Rrs9PYAQkqL` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
237. Eu Busco uma Estrela — Gian & Giovani | `spotify:track:5G6QZFXZLjkYImJOj09aOL` | fontes: 2 | plays: — | Clássicos Sertanejos (editorial); MODÃO RAÍZ / SÓ ANTIGAS
238. Leilão — Luana Marques & De Lukka | `spotify:track:1gZL4LZA2ZCgJdhxC2o8Lx` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS
239. Isso É Coisa de Quem Quer Voltar — Rionegro & Solimões, Maiara & Maraisa | `spotify:track:3uRdOyh1259vfmCAemsjeh` | fontes: 2 | plays: — | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
240. Tenho Ciúmes de Tudo / Esqueci — Gabriel Gava, César Menotti & Fabiano | `spotify:track:0Cksj6ceXYbLdXPHxdnzxR` | fontes: 2 | plays: — | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS
241. Nova York / O Que Tiver Que Vir Virá - Live — César Menotti & Fabiano | `spotify:track:3sKXkUATx7TmlHaID69bQv` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
242. A Flor Que A Gente Assopra — Almir Sater, Renato Teixeira | `spotify:track:0efsynDxwJZ971XgQstsYC` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; SÓ MODÃO RAIZ - AS MAIS TOCADAS
243. Antes de Voltar Pra Casa — Zezé Di Camargo & Luciano | `spotify:track:0NpMp7FoYF4p4NHdbHih0L` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
244. To Fazendo Falta / A Dor Desse Amor — Gusttavo Lima | `spotify:track:3sgaZVByfczBLZEaFivLgb` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO DE VIOLA, CHURRASCO E CACHAÇA
245. Nóis Não Vive Sem Muié — Gilberto & Gilmar | `spotify:track:7CVrVjJGEpwmx5hHaPsxxE` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES; MODÃO RAÍZ / SÓ ANTIGAS
246. Tô indo embora (Participação especial de Di Paullo & Paulino) — Day e Lara, Di Paullo & Paulino | `spotify:track:5GXjoulUhmrs8aveHZS2Hi` | fontes: 2 | plays: — | Sertanejo Raiz (editorial); MODÃO RAÍZ / SÓ ANTIGAS
247. Amor Distante / Inquilina de Violeiro — Luan Santana, Zezé Di Camargo & Luciano | `spotify:track:0BsAtmHSOHw0zKmW9ocxwL` | fontes: 2 | plays: — | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
248. Água de Côco — Leonardo | `spotify:track:2Kl3DOVNjYuGa9NTFnUhnY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
249. O Pau Tora — Gilberto e Gilmar, Tostão | `spotify:track:4k8w49kRUUW2JVbkIomwWo` | fontes: 2 | plays: — | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
250. Nem Mais uma Dúvida — Zezé Di Camargo & Luciano | `spotify:track:0Yb9aMF6uNCjT7lGo0GVco` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
251. Amor de Primavera (Ao Vivo No Casa Filtr) — Diego & Victor Hugo, Guilherme & Benuto, Filtr Music Brasil | `spotify:track:0EtOh0HcAuqRYiDzDAxlyS` | fontes: 2 | plays: — | Modão Sertanejo (editorial); MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
252. Bijuteria — Bruno & Marrone | `spotify:track:0zzpzBd9xxzGL9cBpLWsoy` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
253. Sonho por sonho — Leandro & Leonardo | `spotify:track:77ymaOV0LCtYbBaFmWO4p6` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
254. Na Hora H — Bruno & Marrone | `spotify:track:5emkejiASHAND1L8bzO7Hv` | fontes: 2 | plays: — | versões: 2 | MODÃO DE VIOLA, CHURRASCO E CACHAÇA; MODÃO RAÍZ / SÓ ANTIGAS
255. Sufocado (Drowning) — Zezé Di Camargo & Luciano | `spotify:track:7Hv9lrmirBtXMfFONys0FF` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
256. Cumade e Cumpade — Leandro & Leonardo | `spotify:track:6ewmrm2AGmipR6fGrNj5N1` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
257. Tarde Demais — Zezé Di Camargo & Luciano | `spotify:track:3NGPfdgiwxPvyGoqVeGFIS` | fontes: 2 | plays: — | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
258. Ninguém Faz Igual — Rionegro & Solimões | `spotify:track:16AtFSD3NS8g5r1zT5GGwA` | fontes: 2 | plays: — | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
259. Chora, Viola / Caminheiro / Ladrão De Mulher / O Campeão / A Vaca Já Foi Pro Brejo - Ao Vivo Em Goiânia / 2007 / Medley — Jorge & Mateus | `spotify:track:5HeKtNkRSyNPR4HO1N4a0E` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
260. Vida de Cão — Rionegro & Solimões, Gusttavo Lima | `spotify:track:3mtiQAHYIYcrQzHqmY0lcZ` | fontes: 2 | plays: — | Modão Sertanejo (editorial); MODÃO RAÍZ / SÓ ANTIGAS
261. Tatuagem — Gian & Giovani | `spotify:track:07xBXahfL5cg5psx2v8sUf` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
262. Liga Lá em Casa — Leonardo | `spotify:track:21C6n6ueBm5voamgdLQZ6V` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
263. Tenho Ciúme de Tudo / A Dama de Vermelho / Brigas — Bruno & Marrone | `spotify:track:1VXX4mSXEgvJp9nEWDUGoB` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO DE VIOLA, CHURRASCO E CACHAÇA
264. Choram as Rosas (Lloran las Rosas) — Bruno & Marrone | `spotify:track:4Iz2d6jGRppoA9NXR2ZA0m` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
265. Preciso te encontrar — Rick & Renner | `spotify:track:0pSJkiBcsXtoiy5IB4QaRS` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
266. Eu sem você — Rick & Renner | `spotify:track:5wS5GwIpeLNwAZASmXGnyY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
267. Meu Ex-Amor — Amado Batista | `spotify:track:6043HwryZKIgHh0NFFJlY6` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
268. Chora peito — Chrystian & Ralf | `spotify:track:7k0joE2p2p09S4UOBGUKyX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; SÓ MODÃO RAIZ - AS MAIS TOCADAS
269. Fui Dando Porrada (feat. Clayton & Romário) — Eduardo Costa, Clayton & Romário | `spotify:track:7rhhzD1EaKiqWPuVY32xNl` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
270. Duas camisas - Agora você vai decidir — Milionário & José Rico | `spotify:track:7ty5U04dWIL9w80uxZlSr6` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
271. Dois Passarinhos — Alan e Aladim | `spotify:track:1mpXpmCXms0vASzOXf1bKX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
272. Tarde Demais (feat. Chrystian) — Zezé Di Camargo & Luciano, Chrystian | `spotify:track:4wigYRyvM6kEgmhr4qPwJF` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
273. Primavera — Jorge & Mateus | `spotify:track:3qe1l1SXlr1Vamkt0h3G9b` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS; MODÃO RAÍZ / SÓ ANTIGAS
274. O Último Julgamento — Milionário & José Rico | `spotify:track:0PDdqvJipqnRkAEnGp4fqV` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
275. A Solidão É Uma Ressaca — Bruno & Marrone | `spotify:track:40FXbCrjnGczxxQ1dQlNlX` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
276. Ajeita O Trem Aí — Rionegro & Solimões | `spotify:track:4anI9iTnGboOaIreb4uqpA` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
277. Meia Noite e Meia — Guilherme & Santiago | `spotify:track:4nCqC0hfVNmzEdTfyhhXXX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
278. Ligação Urbana — Bruno & Marrone | `spotify:track:6zN5jlzISkXRv9I5HCTqFc` | fontes: 2 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2); MODÃO SERTANEJO ANTIGO RAIZ
279. Você decide — Rick & Renner | `spotify:track:5u8pXMlhhTrUf9A0krUV8o` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
280. Te amo cada vez mais — João Paulo & Daniel | `spotify:track:58VwG0e9LAA0zKJ6tAd05q` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
281. Roupa De Lua-De-Mel — Gian & Giovani | `spotify:track:59I4zeY0veIyBye6V8Qhsw` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
282. Vivendo por Viver — Zezé Di Camargo & Luciano | `spotify:track:38ruI30eZ3yE5RKCNVC3eX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
283. Deus Me Livre — Althaír & Alexandre | `spotify:track:3RhQ1ECRJUa6fgQfvJf31C` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
284. Cabelo loiro — Tião Carreiro & Pardinho | `spotify:track:20O9TmSRUd33i5wTk30BGV` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
285. Paixão de peão — Rick & Renner | `spotify:track:7aILdJdOoAHJtvlQftL6S1` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
286. A força do amor — Rick & Renner | `spotify:track:6hcz8whoMRGQAwnfIAs1VH` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
287. Amor Distante — Chitãozinho & Xororó, Almir Sater | `spotify:track:3LoThfNNFcBF1WphfxUL6O` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
288. Coração Bandido — Leonardo | `spotify:track:6QCoWo59nWh5ygyP44Kgrl` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
289. O beijo do adeus — Teodoro & Sampaio | `spotify:track:6WFVHSFa4RWwFmE5W48Fij` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
290. É por você que canto - The Sound of Silence — Leandro & Leonardo | `spotify:track:52SYWEp5qz0SRwmejwwHKn` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
291. Que Pescar Que Nada — Bruno & Marrone | `spotify:track:2kNPNRGi88szzMkh74FIR4` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
292. Folha seca — Amado Batista | `spotify:track:3MwHclyzqbCoMkAYL7JmgY` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
293. Meu Coração Só Quer Chorar — Zezé Di Camargo & Luciano | `spotify:track:6jIgLGjjSoL0wLFdPY3cdp` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
294. Leva Minha Timidez — Zezé Di Camargo & Luciano | `spotify:track:0OP07gLuFKLHyV2GhdzyMd` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
295. Amores são coisas da vida — Leandro & Leonardo | `spotify:track:4k9322akT9RUFssNqwLimE` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
296. O que combina comigo é você — Zé Henrique & Gabriel | `spotify:track:7rJrFX4RyhDJNV9nQIPw0y` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
297. Filha — Rick & Renner | `spotify:track:2shrEUKVuVB72t9lBgVxYO` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
298. Te amo pai — Rick & Renner | `spotify:track:1sHZ6PqjVcoNvVbVqDP6BD` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
299. Garanhão da Madrugada — Teodoro & Sampaio | `spotify:track:4gq8CLSNfhN0Ak04XKs590` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
300. Coração na Contra-Mão — Zezé Di Camargo & Luciano | `spotify:track:0xbDX8pNfDw9ygRVcSshRo` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
301. Cuida de mim — João Paulo & Daniel | `spotify:track:241A1yhKNIr1lPgWY8jU48` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
302. Foto 3x4 — Gilberto e Gilmar | `spotify:track:0r8esH7BWomgNqp9dRIy3c` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
303. Vida Cigana — João Pedro e Cristiano | `spotify:track:2lxeumyllZdnMkN5s59a5k` | fontes: 2 | plays: — | versões: 3 | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO RAÍZ / SÓ ANTIGAS
304. Onde Estão Os Meus Passos — Barrerito | `spotify:track:6iggpbmF0CMS6mAnRNq2Lh` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
305. Doce mistério — Leandro & Leonardo | `spotify:track:06tFt4phsF8bJ0BCfCdMzt` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
306. Idas e voltas — Matogrosso & Mathias | `spotify:track:3RbdpeCregnWn1E7tdEVw9` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
307. Leão Domado — Chico Rey & Paraná | `spotify:track:5tmG1iSaOTW40qWBJS9chX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
308. Cade você — Leandro & Leonardo | `spotify:track:3Ud2tX4YhfenPSnp3JldbF` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
309. Secretaria — Amado Batista | `spotify:track:70aAuAkiByBDTDJHnthDY3` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
310. Diz prá mim — Leandro & Leonardo | `spotify:track:5uqzxoR8vddLkXzlovEqjY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
311. Onde foi que eu errei — Leandro & Leonardo | `spotify:track:19Atr8oQOTaSzL7JmjkmxN` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
312. Da Boca pra Fora — Zezé Di Camargo & Luciano | `spotify:track:1EkCjM9tVUTNw9n4rgK63J` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
313. Preciso de um Tempo — Zezé Di Camargo & Luciano | `spotify:track:5WWAP64UOWN0gIhv6qQvYY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
314. Feriado Nacional — Bruno & Marrone | `spotify:track:6r82mJugUyDe1fI8waZDtZ` | fontes: 2 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000; MODÃO SERTANEJO ANTIGO RAIZ
315. Canarinho do peito amarelo — Milionário & José Rico | `spotify:track:5p0iWhKCR57cqXIhy0WoyM` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
316. 1000 Corações — Gian & Giovani | `spotify:track:66A3fQ5TguOa0QjjHIY07L` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
317. Voando Sem Asas — Zezé Di Camargo & Luciano | `spotify:track:4bhVS3HUQ5AxDKITiyy7mb` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
318. Amor dividido — Milionário & José Rico | `spotify:track:5khAUsOUwbfHARaK9qNhpr` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
319. Viajante solitário - O comboio — Cezar & Paulinho | `spotify:track:4u9Ytd7CCVaXaTs5xHaZI9` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
320. Vou Beber Veneno — Gino & Geno | `spotify:track:5hgkBBZ3JQS9lX5BYYbRL3` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
321. Tô Voltando — Gino & Geno | `spotify:track:6O8BmQut2CsAj2KJF6NH52` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
322. Amor Rebelde — Chico Rey & Paraná, Cezar & Paulinho | `spotify:track:7pyF5eghFou5RDlFPOAuJk` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
323. Você Marcou Pra Mim — Althaír & Alexandre | `spotify:track:0fT5eGcbnVhyBqSPg8xaaY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
324. Tapete da Sala — Teodoro & Sampaio | `spotify:track:1iZArV8R17ErdQbawjXOUL` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
325. A morena proibida — Gian & Giovani | `spotify:track:1PLhg8p1Da4maOLiGQfiJF` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
326. Quando a Gente Ama Demais — Zezé Di Camargo & Luciano | `spotify:track:3KKYuFugEv2K9qD53gc6cY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
327. Preciso Ser Amado — Zezé Di Camargo & Luciano | `spotify:track:7G64sbkUXIG7RQQsdkX6Os` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; Sertanejo Antigo - Melhores Modão Anos 70-2000
328. Cerveja — Leandro & Leonardo | `spotify:track:5bDWFV7UCXmswG30XiMAVL` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
329. Ladrão de mulher — Chrystian & Ralf | `spotify:track:3m6ln5TizlAsLlqnET0OTZ` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
330. Você Vai Sentir Saudade — Cleiton E Camargo | `spotify:track:5Sus8Yh5NeBnHsIXhutEFW` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
331. A Vaca já foi pro brejo — Tião Carreiro & Pardinho | `spotify:track:3V2M9B4YMnFQWGpWzvQkj7` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
332. Paixão Proibida — Teodoro & Sampaio, Matogrosso & Mathias | `spotify:track:1aw1mR9MPTEi5jnMYBG33s` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
333. Paixão Goiana — Marília Mendonça, Maiara & Maraisa | `spotify:track:28lDv58S5Sk0rqm56DBMV0` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
334. Fim de semana — Rick & Renner | `spotify:track:1PUI62GjGVvWGS8rml9VWp` | fontes: 2 | plays: — | versões: 4 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
335. Meu Velho Pai — Léo Canhoto & Robertinho | `spotify:track:4H11ZCny8avysgaLUqhP1m` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
336. Bate O Pé — Rionegro & Solimões | `spotify:track:0tggHfGXdr9X5B7ovu0e4q` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
337. Cara ou Coroa (A Cara o Cruz) — Zezé Di Camargo & Luciano | `spotify:track:34D5VDrbkK0IBASbIIkZxZ` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
338. No Colo da Noite — Zé do Rancho & Zé do Pinho | `spotify:track:1A8TeNijmdXD7tyaupgOLw` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
339. Viva a vida ! — Milionário & José Rico | `spotify:track:6b3oRvMM8pISbNu6T7EbMX` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
340. Menina da Aldeia — Lourenco & Lourival | `spotify:track:4j44lM82aQKpoox4u8Lp1k` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
341. Saudade pica pau — Teodoro & Sampaio | `spotify:track:6m9BGkoEu6Nw0TX5xnAAZS` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
342. Eu sou desejo você é paixão - Right Here Waiting — Leandro & Leonardo | `spotify:track:1KPMRklo8HeZrAc10vM7FB` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
343. Seus Olhos — Zezé Di Camargo & Luciano | `spotify:track:6jWuhIpxrzuMitOsXCSLYY` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
344. Inquilina de Violeiro — Brenno Reis & Marco Viola | `spotify:track:4b6SOQbwuaulECe8vPgFlm` | fontes: 2 | plays: — | versões: 3 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
345. Pássaro Sem Ninho — Trio Parada Dura | `spotify:track:31LMh35zigRdIwB2EXPmvY` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
346. Luz Da Minha Vida — Trio Parada Dura | `spotify:track:2OOSPrq9J1weS6Y9x8UY5h` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
347. O Colono — Teixeirinha | `spotify:track:5lewNYZEi1DvVV0VYBzP1M` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
348. Mil Loucuras de Amor — Daniel, Fernando & Sorocaba | `spotify:track:1dbr9eSLDjMqFbveOUcODl` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
349. Sublime renuncia — Leandro & Leonardo | `spotify:track:6deXujnlgRULaXccWceQFH` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
350. Página Virada — San Marino | `spotify:track:5RZLUJaqCJ6vxqdZSj3rSP` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
351. Me Mata De Uma Vez — Trio Parada Dura | `spotify:track:1HeJXsqId1Mh4uOHlspjJ2` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
352. Entre Ela e Eu (Sou Eu) — Bruno & Marrone | `spotify:track:1Ce6rQDVkErS5J6BQT5MeS` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
353. Prazer por Prazer — O Trio do Brasil | `spotify:track:5Z88B6Jl9a9tvnww9ZdABU` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
354. Passa Lá — Trio Parada Dura | `spotify:track:7hFLFVaLAKIfkIQqdi1xj5` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
355. Aqui pra Ela — Teodoro & Sampaio | `spotify:track:18LOgr7SzIPrOgTaPksZ3Y` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
356. Obrigado Ao Homem do Campo — Cezar & Paulinho | `spotify:track:7fM3Pz75LDFn9bjPACdZ1j` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
357. Rédeas Do Possante - Live — César Menotti & Fabiano | `spotify:track:4LmLarg4EaOmK5Hl9QEUID` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
358. Mensagem Pra Ela — César Menotti & Fabiano, Ícaro e Gilmar | `spotify:track:3fCYOOTNKRIQ52bLsUq9X3` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
359. Esta noite como lembrança — Milionário & José Rico | `spotify:track:7h4Ye81gmU2wSkdaEbNSXm` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
360. Volta pro Meu Coração — João Carreiro & Capataz | `spotify:track:2QTgzb5jULMFQFyFcAyCjN` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
361. Meu País — Zezé Di Camargo & Luciano | `spotify:track:5Q66N61agtHB7BZrDN5zt6` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
362. Bruto Rústico e Sistemático — João Carreiro & Capataz | `spotify:track:0e6Aoz9XkUw1sUB1RelTfr` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
363. Pinga Na Garganta — Gino & Geno | `spotify:track:2e2wtAJLYAF1HV1QMt1vlf` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
364. Nóis é caubói (Nóis é xiki nu úrtimo) — Cezar & Paulinho | `spotify:track:1NBsmfPfAaL51c84EjKaVK` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
365. Copo de Vinho — Leandro & Leonardo | `spotify:track:3hw04buzl4oTTV5wah3zsS` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
366. Toneladas de Paixão — Zezé Di Camargo & Luciano | `spotify:track:7m3qQNoYA6l6NNGQlut7vI` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
367. Deu Medo — Leandro & Leonardo | `spotify:track:38s4cUImBLtP6rfUwR4ViM` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
368. Se Ainda Existe Amor — Lourenco & Lourival | `spotify:track:2wUx7tou9LiTDoHInVGDJ4` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
369. Memória Esquecida — Milionário & José Rico | `spotify:track:3EPxZGIWSXWpnxca8q2F3e` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
370. Secretária eletrônica — Leandro & Leonardo | `spotify:track:7uBIFfwyGFhMhGRcFvBHdi` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
371. Mocinhas da Cidade — Nho Belarmino, Nha Gabriela | `spotify:track:3tyNNu6nIhFvbQxgwa9Ebz` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
372. Muda de Vida — Zezé Di Camargo & Luciano | `spotify:track:4bk2nc8wVX534qkBvDYmub` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
373. Onde Anda Você — Di Paullo & Paulino | `spotify:track:3Zv22PWkQFVxUv35aB7PX6` | fontes: 2 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
374. Churrasco de paixão — Gino & Geno | `spotify:track:6cdaZ5xEbIU0E7bW2IUfTM` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
375. Felicidade, Que Saudade de Você — Zezé Di Camargo & Luciano | `spotify:track:1hvh9Q7sd9P13tskLDbBtc` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
376. No calor dos teus abraços — Irmãs Galvão | `spotify:track:1lSN0DUo2wPS3Q7VqDMjAB` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
377. Nosso Amor é Ouro — Zezé Di Camargo & Luciano | `spotify:track:77SMvpVyK2hLHX7XrZlwNR` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
378. O fruto do nosso amor (Amor perfeito) — Amado Batista | `spotify:track:3fvTgzf2qFpZ7FOz6ZPy39` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
379. Estrada Do Amor — Althaír & Alexandre | `spotify:track:7yTQ7v9xP79qaFWGLkoaR8` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
380. Alucinação — Amado Batista | `spotify:track:0ESKuah8riM26VuvXWJiSy` | fontes: 2 | plays: — | versões: 2 | MODÃO SERTANEJO ANTIGO RAIZ; MODÃO RAÍZ / SÓ ANTIGAS
381. Tente Outra Vez — Zezé Di Camargo & Luciano | `spotify:track:2zukOZubVoB1PQ8ASsjjTT` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
382. Madrugada em Meu Olhar — Zezé Di Camargo & Luciano | `spotify:track:1EWbmN4sPma4fNtse6kEIJ` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
383. Roela do eno — Teodoro & Sampaio | `spotify:track:7FHrRRcc3kBSw8hGFVvQ37` | fontes: 2 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS; MODÃO SERTANEJO ANTIGO RAIZ
384. O Xote das Meninas — Luiz Gonzaga | `spotify:track:3eAaRsiAfbTQwfg2UIkE49` | fontes: 1 | plays: 38.880.297 | Top Tracks: Luiz Gonzaga
385. Pagode Russo — Luiz Gonzaga | `spotify:track:7oohAw9hiIMJqnewJ7vhOk` | fontes: 1 | plays: 30.416.224 | Top Tracks: Luiz Gonzaga
386. Numa Sala de Reboco — Luiz Gonzaga | `spotify:track:7q6zyz40cyqctGM446Q5MQ` | fontes: 1 | plays: 26.047.919 | Top Tracks: Luiz Gonzaga
387. O Cheiro Da Carolina — Luiz Gonzaga | `spotify:track:2eTOMVASq9FhCaREtWj4rh` | fontes: 1 | plays: 17.197.593 | Top Tracks: Luiz Gonzaga
388. No Rastro da Lua Cheia — Almir Sater | `spotify:track:0aeV04Z5h76yzLTOt1zo85` | fontes: 1 | plays: 10.342.966 | Top Tracks: Almir Sater
389. Xote Dos Cabeludos — Luiz Gonzaga | `spotify:track:5yWEn2jmPePb21KtyYkjDW` | fontes: 1 | plays: 7.574.276 | Top Tracks: Luiz Gonzaga
390. Marvada Pinga (Moda Da Pinga) — Inezita Barroso | `spotify:track:5QQzvk1759dAwL4T7jxDhg` | fontes: 1 | plays: 4.697.600 | Top Tracks: Inezita Barroso
391. Boiero do Nabileque — Rolando Boldrin | `spotify:track:2xUMlC6zK7r9PSK1FJRPWV` | fontes: 1 | plays: 2.002.621 | Top Tracks: Rolando Boldrin
392. Flor do Cafezal — Cascatinha e Inhana | `spotify:track:6254viEofeTcMdAmV6TfDK` | fontes: 1 | plays: 1.677.531 | Top Tracks: Cascatinha e Inhana
393. Coro de boi — Tonico e Tinoco | `spotify:track:4tegyKuL7lWJNptrwHLglC` | fontes: 1 | plays: 1.602.681 | Top Tracks: Tonico e Tinoco
394. Colcha de Retalho — Cascatinha e Inhana | `spotify:track:64rSFllxQbMtHb7cd8GnO1` | fontes: 1 | plays: 1.475.725 | Top Tracks: Cascatinha e Inhana
395. Chico mulato — Rolando Boldrin | `spotify:track:1ciZf1LyzOhifZZ2ZKvIDE` | fontes: 1 | plays: 1.294.203 | Top Tracks: Rolando Boldrin
396. Rio De Lágrimas (Rio De Piracicaba) — Inezita Barroso | `spotify:track:42tPyeTsJhLpyZLnfQAVjt` | fontes: 1 | plays: 675.343 | Top Tracks: Inezita Barroso
397. Recordações de Ypacaray — Cascatinha e Inhana | `spotify:track:32rThLIhDMva9i4IcBoj2x` | fontes: 1 | plays: 653.049 | Top Tracks: Cascatinha e Inhana
398. Ronda — Inezita Barroso | `spotify:track:7dUofbmdh8is2VBJR8DTjP` | fontes: 1 | plays: 481.375 | Top Tracks: Inezita Barroso
399. Amor de Amigo — João Mineiro e Marciano | `spotify:track:0SsIQdpG2gBns1cYfS2nVL` | fontes: 1 | plays: 452.726 | Top Tracks: João Mineiro e Marciano
400. Cavalo zaino — Rolando Boldrin | `spotify:track:3dVuo9tkkFEhASzOgMFYXi` | fontes: 1 | plays: 360.446 | Top Tracks: Rolando Boldrin
401. Futebol da bicharada — Rolando Boldrin | `spotify:track:2H9wnxt6OQiXLOxKgYPOnl` | fontes: 1 | plays: 329.194 | Top Tracks: Rolando Boldrin
402. Lampião de Gás / Ronda — Inezita Barroso | `spotify:track:6JHYcA2HHeRFjxVRakdkFF` | fontes: 1 | plays: 314.491 | Top Tracks: Inezita Barroso
403. Bonde Camarão — Inezita Barroso | `spotify:track:0BBYVxk5PHTxTasSShTKCD` | fontes: 1 | plays: 300.161 | Top Tracks: Inezita Barroso
404. Viola quebrada — Rolando Boldrin | `spotify:track:0ZnfEDnFpLRj3JEksBOi3m` | fontes: 1 | plays: 291.293 | Top Tracks: Rolando Boldrin
405. Casinha Pequenina — Cascatinha e Inhana | `spotify:track:49NKzdMtQhizwecXWBKuey` | fontes: 1 | plays: 264.465 | Top Tracks: Cascatinha e Inhana
406. Meu Limão, Meu Limoeiro — Inezita Barroso | `spotify:track:1s8GRnI08fNgoo7as3UnlP` | fontes: 1 | plays: 238.859 | Top Tracks: Inezita Barroso
407. Rolinha (La Paloma) — Cascatinha e Inhana | `spotify:track:2NTlgiphg5YbADzcao8WZn` | fontes: 1 | plays: 233.191 | Top Tracks: Cascatinha e Inhana
408. Maringá — Inezita Barroso | `spotify:track:60YqObu4ANJ1BAOi7EQ8tb` | fontes: 1 | plays: 196.269 | Top Tracks: Inezita Barroso
409. Chuvas de Maio — João Mineiro e Marciano | `spotify:track:5eVmCS19eihkYJGJdCZFkq` | fontes: 1 | plays: 184.266 | Top Tracks: João Mineiro e Marciano
410. Saudades De Matão — Inezita Barroso | `spotify:track:74OAtn6TIzDiUZZcEVQefm` | fontes: 1 | plays: 155.116 | Top Tracks: Inezita Barroso
411. Maracatu elegante — Inezita Barroso | `spotify:track:5YKmIePYXkKGDuRQzqYbp5` | fontes: 1 | plays: 122.974 | Top Tracks: Inezita Barroso
412. A Lua é Testemunha — Cascatinha e Inhana | `spotify:track:5jpsqNIxpbQxOy9K7zVW63` | fontes: 1 | plays: 120.199 | Top Tracks: Cascatinha e Inhana
413. Medos e Beijos — João Mineiro e Marciano | `spotify:track:6N0d5lEyFK1V9mR1uLAhMm` | fontes: 1 | plays: 118.452 | Top Tracks: João Mineiro e Marciano
414. Roupa de Cama — João Mineiro e Marciano | `spotify:track:5shO2pdn6o1q6NJmHxEPQ0` | fontes: 1 | plays: 98.755 | Top Tracks: João Mineiro e Marciano
415. Essa Noite Será Só De Nós Dois — João Mineiro e Marciano | `spotify:track:3nRFTJxJIuVnjMXv0T3FN4` | fontes: 1 | plays: 89.382 | Top Tracks: João Mineiro e Marciano
416. Coração Ferido — Cascatinha e Inhana | `spotify:track:5D9wrD6i6msoJz0V3GccTU` | fontes: 1 | plays: 78.283 | Top Tracks: Cascatinha e Inhana
417. Não Posso Sair — João Mineiro e Marciano | `spotify:track:475CXHpbZLA2vZ0Cr7Rjo6` | fontes: 1 | plays: 49.850 | Top Tracks: João Mineiro e Marciano
418. Desilusão — João Mineiro e Marciano | `spotify:track:7hQiIPornROSpfVlj3JclR` | fontes: 1 | plays: 48.568 | Top Tracks: João Mineiro e Marciano
419. Amanheço No Bar — João Mineiro e Marciano | `spotify:track:40cZ1ShLuvHGV5EptAme27` | fontes: 1 | plays: 45.175 | Top Tracks: João Mineiro e Marciano
420. O Homem de Nazareth — João Mineiro e Marciano | `spotify:track:4x4LaoTcpq8ky5t9bW7Koe` | fontes: 1 | plays: 33.711 | Top Tracks: João Mineiro e Marciano
421. Preto de Alma Branca — Tião Carreiro e Pardinho | `spotify:track:4xNoB7MmyPblnPXYQTCiLh` | fontes: 1 | plays: 14.050 | Top Tracks: Tião Carreiro e Pardinho
422. Cena Íntima — João Mineiro e Marciano | `spotify:track:4cbhQVV3QaC8furTHRwP9Q` | fontes: 1 | plays: 12.420 | Top Tracks: João Mineiro e Marciano
423. Cavaleiros do Bom Jesus — Tião Carreiro e Pardinho | `spotify:track:4dhvP4mdZ00FFPDt2wIsel` | fontes: 1 | plays: 1.083 | Top Tracks: Tião Carreiro e Pardinho
424. Caboclinha Malvada — Tião Carreiro e Pardinho | `spotify:track:4gD2jUYK4mm4dMJc67rWX0` | fontes: 1 | plays: 1.029 | Top Tracks: Tião Carreiro e Pardinho
425. Destinos Iguais — Chitãozinho e Xororó | `spotify:track:4aCyrxwP8GfJaxSqV0Pxrc` | fontes: 1 | plays: — | Top Tracks: Chitãozinho e Xororó
426. Último Adeus / Blusa Vermelha — Diego & Arnaldo, Zé Neto & Cristiano | `spotify:track:4M5C7DbQ91RM3HZskzPJcS` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
427. ALÔ — Chitãozinho & Xororó | `spotify:track:3rqRiXTx1PPc4jc7bOTOdb` | fontes: 1 | plays: — | MODÃO SERTANEJO ANTIGO RAIZ
428. Marca Evidente — Israel & Rodolffo | `spotify:track:6NioqVBfrtXcmzQUxHxqGf` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
429. Boate Azul / Ainda Ontem Chorei De Saudade — Bruno & Marrone, Chitãozinho & Xororó | `spotify:track:6RoKhXERRpE20DzaDK8sUC` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
430. Apelido Carinhoso — Gusttavo Lima | `spotify:track:5xYsacjSZrSYJQDacIs0tq` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
431. É Por Você Que Eu Canto (The Sound of Silence) / Eu Sou Desejo, Você É Paixão (Right Here Waiting) — Fred & Fabrício | `spotify:track:0cz1fgN1Io4Gd1LGtkLBex` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
432. Borbulhas de Amor — Gusttavo Lima | `spotify:track:4sjF3PWH2EIHrwmAmckRPn` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
433. Última Pescaria — Tião Carreiro e Pardinho | `spotify:track:3aJN4MJtrTzqao4DcmAX8D` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
434. Pout Pourri: Proposta / Amargurado — Mayck & Lyan | `spotify:track:1juA0SMWPUx3JrqxA9N9kv` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
435. Foi Na Base Do Ódio — Bruno & Marrone | `spotify:track:6u2R6fxzas3GWLLg0DewuU` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
436. Valentão — Tião Carreiro e Pardinho | `spotify:track:7F4PgmBVavokG7V5mqOYb1` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
437. Um Louco / Deixaria Tudo / Eu Mereço — Junior Marques, Fred e Fabrício, Ícaro e Gilmar | `spotify:track:55J1z3meyhItjDDqHM9Ti6` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
438. Resposta do Bombardeio — Tião Carreiro e Pardinho | `spotify:track:5pJ5TPVqk0ixooAHa2Wiwe` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
439. Último Adeus / Avião Das Nove — Zé Neto & Cristiano, Gian & Giovani, Cezar & Paulinho | `spotify:track:1m8r9EeV5g8ChJFekwBglN` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
440. Saúde, Paz e Amor — Tião Carreiro e Pardinho | `spotify:track:5PHMInWYSBHRaTFGSfXCEF` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
441. Biquinha de Água Limpa — Tião Carreiro e Pardinho | `spotify:track:4ZIvgWCcbUS646KIBlveQq` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
442. Te Amo Silencioso — Thácio, Clayton & Romário | `spotify:track:5BNl7dTXKlj7Vi0cFOtpmu` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
443. Flores Em Vida — ZeZé Di Camargo | `spotify:track:5KUquu8L8azxlZjfCmKIfb` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
444. Moda do Corinthiano — Tião Carreiro e Pardinho | `spotify:track:7BWmGmPpv6xYQ6PKCF5vqm` | fontes: 1 | plays: — | Top Tracks: Tião Carreiro e Pardinho
445. Jogado Na Rua / Casa Amarela — Guilherme & Santiago, Guilherme & Benuto | `spotify:track:0fnAl6Xb8zfsILFFwwGFkn` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
446. Mala Amarela — Zé Henrique & Gabriel | `spotify:track:6v7OZ5w2y22LF1tni2H9vr` | fontes: 1 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS
447. Planos Impossíveis — Jads & Jadson | `spotify:track:7oqARxK7yPG9U0M3dG0VrR` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
448. Maria Breteira — Guto & Nando, Edson & Hudson | `spotify:track:4yxnYlZLpU7cR4UnoKtXrj` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
449. Tô Bem — Simaria | `spotify:track:1EM8eeis0fqn5HKtaxYIv8` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
450. Mistérios — Jorge & Mateus | `spotify:track:6yNcZpBQOMoMRNow1bYhub` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
451. Estrada Afora — Sula Miranda | `spotify:track:3bOYdQSc349BAOPIWNNEyM` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
452. Os Dez Mandamentos do Amor — Chama Chuva, Eduardo Costa | `spotify:track:2eXz9aJfsOO3fv5qNtpCuW` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
453. Exigente — Deu Bão, Luan Pereira, Bison e Comassetto | `spotify:track:3y1DTmkETpAhDePWF7Uiis` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES
454. Ta Vivendo Errado (Oi Obrigado) — Thales Lessa, Panda, Ícaro e Gilmar, Humberto & Ronaldo | `spotify:track:6a4RFmgChPXCJV6ROtHi7n` | fontes: 1 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
455. OLHA A MORAL — Luan Santana | `spotify:track:5pf1m4jd25Z23seuTewHv3` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
456. Pecado de Amor — Leonardo, Bruno & Marrone, Cabaré | `spotify:track:5EmlbSncQN8QYgFK84Hr6Y` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
457. Capa De Revista — Gilberto e Gilmar | `spotify:track:55wAsl8e1H4zbB4IEeZYAB` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
458. Eu Não Sou Terapia — Danilo e Davi | `spotify:track:6DZNdbAQhwlZvwSO6Z3E5z` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
459. Convite de Casamento — Gian & Giovani | `spotify:track:7pKyYWMqms9rjgEKKj7sWU` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
460. O Que Tiver Que Vir Virá — Chrystian & Ralf | `spotify:track:7yhVuRpE4Brl4vdF1vojBb` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
461. Só Com Ela — Murilo Huff, Matheus Fernandes | `spotify:track:7az7NyQSqKGs3sXFlTCAr4` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
462. Bebo e Do Trabai — Sandro & Ronaldo, Rick & Renner | `spotify:track:0kwHrOtukwcyqxLP4JxhY4` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
463. Mundão moderno — Bison e Comassetto | `spotify:track:5iQhTuGIZjx1xQi1UmC24s` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
464. Amiga Linda — João Bosco & Vinícius | `spotify:track:5rnfth9hauHQdyiW72qk4K` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
465. Todo Mundo Menos Eu — Hugo & Guilherme, Ana Castela | `spotify:track:7CIx2glE3HjBtXRrZzfowf` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
466. Ponto de Equilíbrio — Chama Chuva | `spotify:track:5iY1SAhfoz4WOxjVkVzvYy` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
467. Cds e Livros (Faixa Bônus) — Léo Magalhães | `spotify:track:1DoqCxV1dJOfzVMBIfo64g` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
468. Não precisa perdão — João Paulo & Daniel | `spotify:track:62PsV9XXLUgBwj4FrUskN9` | fontes: 1 | plays: — | versões: 2 | MODÃO RAÍZ / SÓ ANTIGAS
469. Na Conta Da Loucura — Bruno & Marrone | `spotify:track:2EVaHMfXlWw4ANf6Mb8c5P` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
470. Deixaria Tudo (Dejaria Todo) / Programa de Fim de Semana / Ela é Demais — Guilherme & Benuto | `spotify:track:2uyIUZDreHqfdX2OGVT52j` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
471. Mundão Esquisito — US Agroboy | `spotify:track:3bNBxsMxaRnRVoBJ8Lm3iu` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
472. Chama Eu — Clayton & Romário | `spotify:track:60cWBhnz98W496iAB7GwBa` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
473. Como Você Fazia — Simaria | `spotify:track:46rihQ8IRB8uS7p2sHrMyd` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
474. Meu Silêncio — Matheus & Kauan, Simone Mendes | `spotify:track:0ycQtDnc4mOcefV6yyV6dm` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
475. ⁠Igrejinha Azul / Quadros — Resenha Dos Brutos, Antony & Gabriel, João Nelore & Texano, Fiduma & Jeca | `spotify:track:22wQxYWs55aieUH58hbR3r` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
476. Pé de bode - Pisa no freio, Zé — Cezar & Paulinho | `spotify:track:3sMFcwBXf1n2XEtgJWMa72` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
477. Pula a Parte Que Cê Chora — Bruno Rosa | `spotify:track:3W1RkiwCzutQVBYtDXyyND` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
478. Amo Você — Nando Moreno, Jads & Jadson | `spotify:track:5wtzZaa0e3rnxJtgxrV8A1` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
479. Eu Quero Te Amar — Bruno & Marrone | `spotify:track:7hHjrTfOCO6pXaSVQhf9RY` | fontes: 1 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
480. Cadeira Amarelinha — Thiago Carvalho | `spotify:track:5w19WgZYgBI9uaC1SqrUpn` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
481. Amor Não Vai Faltar — Bruno & Marrone | `spotify:track:46QgKZU6r4u5rFkdx0bizQ` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
482. O Country Respira — Samuel Sorocabinha | `spotify:track:3qfAIk9AuTEdcLUrvJPFwC` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
483. Porta de Bar — Hugo & Guilherme, Vh & Alexandre, No Pelo | `spotify:track:1jfbTAgaUVSZDMQF06Oz0P` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
484. Prato do dia (Participação especial de Teodoro & Sampaio) — Daniel, Teodoro & Sampaio | `spotify:track:5IrCXJmFLfynpXMAYoAZjR` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
485. Inventor dos Amores / Cor de Ouro — Gusttavo Lima | `spotify:track:2aQEcsvbbK18bEYgEKdsqw` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
486. Não Mexe nas Minhas Gavetas — Danilo e Davi | `spotify:track:1CqUGmt2Cyn2vvvAyQKJZQ` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
487. Vivi Pra Ver — Alex & Medina | `spotify:track:7y5f4RLJfjS5SY3M9ejPLW` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
488. Pantanal — Teodoro & Sampaio | `spotify:track:0EMq5oTy960g88eIet1l1g` | fontes: 1 | plays: — | Sertanejo Raiz (editorial)
489. Se É Amor Não Sei — Lauana Prado | `spotify:track:4cRmNJ41iphzRffPkTZHvQ` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
490. Começar De Novo / Deu Medo — Bruno Rosa | `spotify:track:3DFAkEClAQPfqWneHpCsuF` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
491. Encantos da natureza — Cezar & Paulinho | `spotify:track:6uhHpsW5gp7Ffs4B5TXtZz` | fontes: 1 | plays: — | MODÃO RAÍZ / SÓ ANTIGAS
492. Eu Fico e Não Vou Embora — Lendas 67, Michel Teló, Anderson Nogueira | `spotify:track:584F4rmUDc04HkIEvURwyr` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
493. Troca de Calçada — Marília Mendonça | `spotify:track:4AAIAVjSyiq1N7SXKkwXZe` | fontes: 1 | plays: — | MODÃO SERTANEJO ANTIGO - MAIS TOCADAS
494. Juro — Cezar & Paulinho | `spotify:track:0Xo8Gw2JeYwhtvq8DeVqKD` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
495. Meu Pix é Meu Zap — Augusto & Ruan Victor | `spotify:track:0fSc18WibcNkRX25xo4fVe` | fontes: 1 | plays: — | MODÃO DE VIOLA, CHURRASCO E CACHAÇA
496. Sonho Por Sonho / Locutor — Débora & Daniela | `spotify:track:5GEtEC8Sh05eoTfI6S4rfe` | fontes: 1 | plays: — | Modão Sertanejo (editorial)
497. Obrigado, Deus — Thácio | `spotify:track:4crG0HbhyPfHyfMhSEqMbI` | fontes: 1 | plays: — | Sertanejo Antigo - Melhores Modão Anos 70-2000
498. Tem Que Ser Você — Victor & Leo | `spotify:track:6aENzUj0YaGwln4AmsK3nb` | fontes: 1 | plays: — | MODÃO SERTANEJO RAIZ - SÓ AS MELHORES (2)
499. Fez História — William Couto e Adriano | `spotify:track:31muw04qxhQGB5aaUPNLIB` | fontes: 1 | plays: — | SÓ MODÃO RAIZ - AS MAIS TOCADAS
500. Ignora — Felipe e Rodrigo | `spotify:track:0dI5yI0wplyuwBMEGKXeJC` | fontes: 1 | plays: — | Modão Sertanejo (editorial)

## Apêndice — pot-pourris/medleys excluídos da lista-mestra

Não avaliáveis como uma só música; as músicas individuais que os compõem podem aparecer separadamente na lista.

- Pot Pourri de Pagode: Pagode na Poesia / Grito de Liberdade! / Sede de Mudança / A Sereia e o Nego ď água / Trono da Saudade! — Goiano & Paranaense | `spotify:track:6Co3fvBBkSnQ8yCkGJdfjk`
- Pot-Pourri de Pagodes de Viola: Cada um Com Seus Problemas / Pagode Na Praça / Viola Pagodeira — Jads & Jadson | `spotify:track:17jAUkWWi2UauLQb0EaYA2`
- Pot-Pourri de Toadas de Viola: Oi Paixão / Amor e Saudade / Vide, Vida Marvada — Jads & Jadson | `spotify:track:1WRAIlPrcIwwzvSRw28OaV`
- Pot-Pourri: Amor Perfeito / Tô Fazendo Falta / As Quatro Estações — Hugo & Guilherme, Marília Mendonça, Henrique & Juliano | `spotify:track:02ZKDw25OeDJ4WDU7pOZso`
- Pot-Pourri: Chico Mineiro / Tristeza do Jeca / Moreninha Linda — Michel Teló | `spotify:track:5uu61Dkp9jUdwDkn9wsxLc`
- Pot-Pourri: Espinhos da Vida / Pedaço de Minha Vida — César Menotti & Fabiano | `spotify:track:1w7pXD2jgcHN7HQc8xqV8T`
- Pot-Pourri: Festa de Rodeio / Bailão de Peão / Mexe Que É Bom — Chitãozinho & Xororó, Leonardo, Zezé Di Camargo & Luciano, Amigos | `spotify:track:5pFmXv34SUG3kGMYiJ4NnH`
- Pot-Pourri: Fio de Cabelo / Telefone Mudo — Michel Teló | `spotify:track:4P3ZBDbPkjYvX18PMaSRwK`
- Pot-Pourri: Fome De Amor / O Abajur / Hoje Eu Topo Tudo O Que Vier — Gilberto & Gilmar | `spotify:track:07pUDUT61R6M5egg8L6P5H`
- Pot-Pourri: Página de Amigos / Tentei Te Esquecer — Gusttavo Lima | `spotify:track:1CWNEblY3GC6XqdH3hoVw1`
- Pot-Pourri: Pão de Mel/ Locutor — Gusttavo Lima | `spotify:track:7fIFKIxCyr7uHKM72L2F5E`
- Pot-Pourri: Rodo Sem Borracha / É Isso Que a Galera Quer / Casar Pra Que? — Juliano Cezar | `spotify:track:3Kjl6BechCWtpFrpzO4JcO`
- Pot-Pourri: Te Amar Foi Ilusão / Passou da Conta / O Grande Amor da Minha Vida (Convite de Casamento) / Agora Vai — Hugo & Guilherme, Marília Mendonça, Dilsinho, Juliano | `spotify:track:6HTmn2dm2OKBPNtgMyb986`
- Pot-Pourri: Tranque a Porta e Me Beija / Amor Rebelde — César Menotti & Fabiano | `spotify:track:5wxcDUrNid0PltVrz5HBIq`
- Pot-Pourri: Vá pro Inferno Com Seu Amor / Canção de um Amor Distante — Alan & Alladin | `spotify:track:76SbD5MIYtGDZSEbEN14XQ`

_Gerado em 2026-12-04 a partir do Spotify via `spotify-api`. Nenhuma letra foi checada nesta etapa e nenhuma playlist foi editada._
