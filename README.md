# christian-safe-playlists

Repertórios de músicas **não-gospel** com letras filtradas pela teologia cristã reformada — para ouvir sem abrir mão da fé. Cada gênero tem sua pasta, sua planilha de avaliação e sua playlist no Spotify.

O primeiro gênero é o **sertanejo (modão / sertanejo raiz)**: 500 músicas avaliadas, uma por uma, com o motivo de cada aprovação ou exclusão registrado e verificável.

O segundo gênero é o **rock dos anos 90/00**: 500 músicas avaliadas pelo mesmo método e o mesmo filtro, incluindo bandas como Red Hot Chili Peppers, Green Day, Blink-182, Hoobastank, Evanescence, Weezer e System of a Down, além do rock brasileiro dos anos 90/00 (83 das 500).

## A playlist

🎧 **Modão Sertanejo - Christian Safe** — 205 faixas
https://open.spotify.com/playlist/4sCNMdHIESZH78bKPco7Sc

## Resultado da avaliação — sertanejo (500 músicas)

| Status | Quantidade | O que significa |
|---|---:|---|
| `approved` | 168 | Letra limpa pelo filtro abaixo — 165 entraram na playlist |
| `rejected` | 173 | Letra viola o filtro (motivo + trecho citados) |
| `borderline` | 129 | Verso ambíguo; não entrou sem decisão explícita |
| `out_of_genre` | 24 | Letra limpa, mas não é modão/sertanejo raiz |
| `duplicate` | 6 | Mesma música já avaliada ou já na playlist |
| **Total avaliado** | **500** | |

Além das 500, o repositório registra as **40 faixas pré-existentes** que já estavam na playlist e aparecem nas fontes do Spotify, e as **26 faixas lyric-clean excluídas só pelo critério do Spotify** (ver "Regra do Spotify" abaixo). Total de linhas no repertório: 566.

## A playlist — rock 90s/00s

🎧 **Rock 90s/00s - Christian Safe** — 131 faixas
https://open.spotify.com/playlist/2zlPYeyusluElQVOOgfoDN

## Resultado da avaliação — rock 90s/00s (500 músicas)

| Status | Quantidade | O que significa |
|---|---:|---|
| `approved` | 132 | Letra limpa pelo filtro abaixo — 131 entraram na playlist |
| `rejected` | 146 | Letra viola o filtro (motivo + trecho citados) |
| `borderline` | 99 | Verso ambíguo; não entrou sem decisão explícita |
| `out_of_period` | 119 | Fora do recorte 90s/00s — a maioria, clássicos dos anos 70/80 que entraram via playlists de Rock Classics |
| `duplicate` | 4 | Mesma música já avaliada ou já na playlist |
| **Total avaliado** | **500** | |

As 119 fora do período são, em sua maioria, clássicos dos anos 70 e 80 (ex.: *Stairway to Heaven*, *Hotel California*, *Bohemian Rhapsody*, *Sweet Child O' Mine*, *Livin' On A Prayer*) que aparecem nas playlists de rock 90s/00s e de Rock Classics do Spotify. A data considerada é a da obra original — versão ao vivo, remaster ou regravação não muda o ano (ex.: *Pra Dizer Adeus*, dos Titãs, é de 1985 mesmo com o sucesso vindo do *Acústico MTV* de 1997; se um dia Renato decidir aceitar obras dos anos 80 regravadas nos 90, ela seria aprovada pela letra).

Como foram escolhidas as 500 do rock: mesmo método do sertanejo — 14 playlists editoriais (*90s Rock Anthems*, *00s Rock Anthems*, *Rock Classics* etc.), 49 playlists de usuários mais seguidas nas buscas por rock 90s/00s e Top Tracks de 58 artistas. Foram coletadas 4.023 faixas únicas; o ranking é por número de fontes, depois plays conhecidos (só via Top Tracks), depois melhor posição. A lista completa está em [`rock/master-500.md`](rock/master-500.md).

## O critério — teologia reformada (Cinco Solas)

O filtro é o da **teologia reformada**, resumida nos Cinco Solas:

- **Sola Scriptura** — só a Escritura é a autoridade final de fé e prática.
- **Sola Fide** — a justificação é somente pela fé.
- **Sola Gratia** — a salvação é somente pela graça.
- **Solus Christus** — Cristo é o único mediador entre Deus e os homens.
- **Soli Deo Gloria** — só a Deus a glória.

### Sempre fora

- Traição / infidelidade
- Sexo fora do casamento, ou insinuação sexual (quarto, suor, corpo, cama)
- Bebida / drogas / boate glorificadas, ou usadas para esquecer
- Violência / vingança glorificadas
- Palavrão / blasfêmia
- Ocultismo, superstição, sorte ou destino como poder
- Salvação por obras, méritos, indulgências, purgatório
- Glória ao homem, ao dinheiro, à fama ou a qualquer criatura
- **Qualquer invocação, oração, pedido, voto, promessa, romaria ou louvor a Maria ou a santos católicos** (ex.: "Por Nossa Senhora", romaria a Aparecida, pedir ajuda a São José / São Cristóvão / Santo Antônio). Isso vale por *Solus Christus*: só Cristo intercede.

### Dentro

Amor fiel, casamento, saudade, família, fé somente em Deus/Cristo, vida no campo, trabalho, amizade, arrependimento e superação.

### Regras de interpretação

- **Mencionar Maria não é invocar Maria.** Falar dela como o que ela é — serva de Deus, mãe de Jesus enquanto homem — é permitido. Invocar, pedir ou louvar é proibido.
- **Festas tradicionais como cenário são permitidas.** Menções a festa de São João, festa do Divino etc. como ambiente cultural passam; invocar o santo não passa.
- **Narrar um pecado não é celebrá-lo.** Uma música que conta uma traição para lamentá-la ou encerrá-la (ex.: *Telefone Mudo*, *Página de Amigos*, *Fuscão Preto*) passa. Uma que celebra ou pratica o pecado, não.
- **Na dúvida, exclui.** Verso ambíguo vira `borderline` e não entra na playlist sem decisão explícita.
- **Ressalvas são registradas**, não escondidas. Ex.: *Vida Boa* ("marvada pinga" só como item comprado, sem cena de bebida), *Besta Ruana* (morte por misericórdia de mula ferida, narrada com luto), *Preto de Alma Branca* (expressão datada no título; a música denuncia a injustiça).

## Metodologia

### 1. Como foram escolhidas as 500

O Spotify não devolve número de plays por faixa na API usada, então a popularidade foi aproximada por:

1. Playlists **editoriais** do Spotify: *Clássicos Sertanejos*, *Sertanejo Raiz*, *Modão Sertanejo*.
2. Playlists de **usuários mais seguidas** nas buscas por "sertanejo raiz" e "modão sertanejo".
3. **Top Tracks** de 17 artistas principais (Tonico & Tinoco, Tião Carreiro & Pardinho, Sérgio Reis, Almir Sater, Chitãozinho & Xororó, Trio Parada Dura, Luiz Gonzaga, Cascatinha & Inhana, João Mineiro & Marciano, Milionário & José Rico, Leandro & Leonardo, Zezé Di Camargo & Luciano, Bruno & Marrone, Daniel, Inezita Barroso, Rolando Boldrin, Pedro Bento & Zé da Estrada).

Foram coletadas ~3.000 faixas, deduplicadas por título (versões ao vivo/estúdio fundidas, ficando a gravação mais popular). Ranking: 1º) em quantas fontes a música aparece; 2º) plays conhecidos (só via Top Tracks); 3º) melhor posição numa playlist. A lista completa está em [`sertanejo/master-500.md`](sertanejo/master-500.md).

### 2. Como as letras foram verificadas

A letra **completa** de cada música foi conferida em letras.mus.br, Cifra Club, Vagalume e YouTube — não só o refrão. Cada avaliação registra o motivo e, quando disponível, o trecho exato da letra que pesou. Quando a letra não foi localizada, a música ficou como `borderline` (não aprovada sem verificação).

### 3. Regra do Spotify (critério único de seleção)

Só entra na playlist o que está nas fontes do Spotify acima. Por isso **26 músicas com letra aprovada ficaram fora** da playlist nova: elas não apareceram em nenhuma fonte coletada (ex.: *Súplica Cearense*, *Lampião de Gás*, *Viola Cabocla*). Elas estão no repertório com status `excluded_spotify_criterion`, para que a exclusão seja visível e discutível.

### 4. Sem substituições

- Só entra a **gravação original** do artista indicado. Se ela não existe no Spotify, a música não entra — não se substitui por cover, regravação de outro artista ou outra versão sem aprovação.
- **Pot-pourris / medleys não contam como faixa avulsa.** Se a faixa do Spotify é um pot-pourri que inclui uma música reprovada, a faixa inteira é reprovada. Cada aprovação foi conferida como faixa avulsa (ex.: *Só Dá Você na Minha Vida*, *Amor de Carnaval* e *Agenda Rabiscada* têm versões pot-pourri no Spotify; as que entraram são as avulsas).
- Títulos genéricos (*Saudade*, *Princesa*, *Índia*) podem ser músicas diferentes com o mesmo nome: vale a gravação indicada pelo `spotify_uri`.

## Arquivos

```
christian-safe-playlists/
├── README.md                  # este arquivo
├── sertanejo/
│   ├── repertoire.csv         # 566 linhas: as 500 avaliadas + 40 pré-existentes + 26 excluídas pelo critério Spotify
│   ├── repertoire.json        # os mesmos dados em JSON, com metadados e resumo
│   ├── playlist.md            # as 205 faixas da playlist, na ordem em que foram adicionadas
│   └── master-500.md          # a lista-mestre das 500, com fontes de popularidade
└── rock/
    ├── repertoire.csv         # 500 linhas: as 500 avaliadas de rock 90s/00s
    ├── repertoire.json        # os mesmos dados em JSON, com metadados e resumo
    ├── playlist.md            # as 131 faixas da playlist, na ordem em que foram adicionadas
    └── master-500.md          # a lista-mestre das 500, com fontes de popularidade
```

### Colunas do `repertoire.csv` / `repertoire.json`

| Coluna | Descrição |
|---|---|
| `rank` | Posição no ranking de popularidade (1–500). Vazio para as 40 pré-existentes e as 26 excluídas, que não fazem parte do master-500. |
| `title` | Título (conforme o Spotify). |
| `artist` | Artista da gravação indicada. |
| `spotify_uri` | URI da faixa no Spotify (`spotify:track:...`). |
| `status` | `approved`, `rejected`, `borderline`, `out_of_genre`, `out_of_period`, `duplicate` ou `excluded_spotify_criterion`. No rock, `out_of_period` marca músicas fora do recorte 90s/00s. |
| `reason` | Motivo da decisão, em português. |
| `lyric_quote` | Trecho da letra que pesou na decisão (quando disponível no relatório de avaliação). |
| `source_playlists` | Playlists/fontes do Spotify em que a música aparece (quando conhecido). |
| `in_playlist` | `yes` / `no` — está na playlist atual? |

### Observações sobre os dados

- **3 aprovadas não entraram na playlist:** *Não Aprendi Dizer Adeus* (versão Luana Marques & De Lukka, duplicata da versão de Leandro & Leonardo), *Índia* (versão Daniel, duplicata da versão de Cascatinha & Inhana) e *Na Hora de Amar* (Gusttavo Lima, letra limpa mas fora do gênero — contemporâneo/universitário, decisão pendente). Todas estão marcadas `approved` + `in_playlist=no`, com o motivo no campo `reason`.
- **1 duplicata está na playlist:** *Meu Reino Encantado* (Daniel) aparece como rank 203 com status `duplicate` (a gravação já estava na playlist como uma das 40 pré-existentes) e também como linha pré-existente — é a mesma gravação, `spotify:track:1zG8GtQ2xSNFvqz2eIfH1j`, listada nos dois contextos.
- **"Proposta" (rank 51) é `borderline`, não aprovada.** Numa avaliação posterior (rank 434, pot-pourri *Proposta / Amargurado*), o avaliador concluiu que a letra de *Proposta* não passa e registrou um conflito; a conclusão correta, conforme o registro original, é que *Proposta* (César Menotti & Fabiano) sempre foi `borderline` e nunca entrou na playlist. O rank 434 está avaliado separadamente, como `borderline`.
- **Nem toda linha tem `lyric_quote`.** Todas as 168 aprovadas e 168 das 173 reprovadas têm trecho citado; nas `borderline` (53 de 129) e nas `out_of_genre`, muitas decisões se baseiam em resumo da letra ou em letra não localizada, e o campo fica vazio em vez de inventar uma citação. O campo `reason` está preenchido em todas as 566 linhas.
- **Playlist antiga substituída.** Antes do critério Spotify havia uma playlist de 66 faixas (`spotify:playlist:39xowSbP1JPZeLSWBxjZXZ`); ela foi substituída pela atual, de 205 faixas (`spotify:playlist:4sCNMdHIESZH78bKPco7Sc`). A API do Spotify não permite apagar playlist, então a antiga pode ainda existir e deve ser apagada manualmente no app, se desejado.

### Rock 90s/00s

- **1 aprovada não entrou na playlist:** *Só Os Loucos Sabem* (Charlie Brown Jr., rank 131) — passou no filtro de letra, mas está retida aguardando decisão de período do Renato: o álbum *Camisa 10 Joga Bola Até na Chuva* é de 25/09/2009 (dentro dos anos 2000), mas o single saiu em março de 2010 (fora do período). Está marcada `approved` + `in_playlist=no`.
- **Ressalvas registradas no rock:** *Viva La Vida* ("I know St. Peter won't call my name" é só menção a São Pedro, não invocação); *O que sobrou do céu* (menção passageira à cerveja gelada como elemento da cena de rua, sem bebida ou embriaguez); *My Own Prison* (Gabriel aparece só como testemunha, não como invocação a anjo ou santo); *Breaking the Habit* (o vício é narrado para ser abandonado, não celebrado); *Never Too Late* (o suicídio é mencionado só para ser contrariado — "nunca é tarde demais"); *A Estrada* (verso amoroso íntimo, mas terno e sem ato sexual explícito); *My Immortal* ("presença que permanece" é metáfora de luto, não comunicação com mortos).
- **Nem toda linha do rock tem `lyric_quote`.** Todas as 132 aprovadas e as 146 reprovadas têm trecho citado; 36 linhas ficam sem citação (25 `out_of_period`, 9 `borderline`, 2 `duplicate`), porque o relatório de avaliação deu o motivo sem trecho citável — o campo fica vazio em vez de inventar uma citação. O campo `reason` está preenchido nas 500 linhas.
- **Duplicatas do rock:** *Só Hoje (Acústico)* (rank 335, mesma letra do rank 254), *With Arms Wide Open (New Version With Strings)* (rank 426, mesma do rank 250), *Under Pressure* (rank 447, mesma do rank 343, fora do período) e *Não Olhe Pra Trás (feat. Lenine) — Ao Vivo* (rank 472, mesma do rank 436).
- **Casos de período no rock:** *Cocaine* (rank 471, 1977) e *La Grange* (rank 475, 1973) contam como `out_of_period`, não como reprovadas, seguindo o padrão dos lotes anteriores (fora do período conta como fora do período mesmo quando o conteúdo também reprovaria). *À Sua Maneira — Ao Vivo* (rank 350) conta como `rejected`, não duplicata, porque a letra já era FAIL no rank 165.

## Como contribuir / corrigir

Discorda de uma avaliação? Abra uma **issue** informando:

1. A música (título + artista + `spotify_uri` ou rank).
2. O trecho exato da letra que muda a decisão, com a fonte (link de letras.mus.br, Cifra Club etc.).
3. Qual status você propõe e por quê, conforme o critério acima.

Correções de dados (título, artista, URI, fonte) também são bem-vindas por issue ou pull request. Não envie sugestão de música sem a letra completa e sem indicar a gravação exata no Spotify.

## Próximos gêneros

Este repositório foi criado para receber outros estilos depois do sertanejo, cada um com sua pasta, seu repertório avaliado e sua playlist — sempre com o mesmo critério e a mesma transparência. O rock dos anos 90/00 já foi adicionado (pasta `rock/`).

---

*Conteúdo avaliado em 2026-12-04. Trechos de letras são citados apenas para fins de análise e verificação, conforme o critério acima.*
