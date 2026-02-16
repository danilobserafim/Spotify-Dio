# Projeto Educacional Neo4j - DIO

## 🎯 Objetivo do Projeto

Este projeto foi desenvolvido com finalidade **educacional** para apoiar
o curso de **Neo4j** na plataforma DIO.

O objetivo é demonstrar, na prática:

-   Modelagem de dados orientada a grafos
-   Criação de nós e relacionamentos
-   Manipulação de dados com Cypher
-   Simulação de comportamento de usuários
-   Fundamentos de recomendação baseada em grafos

O domínio escolhido foi um mini ecossistema de streaming musical.

------------------------------------------------------------------------

# 🧠 Conceitos Trabalhados

-   Modelagem em grafos vs modelo relacional
-   Tipos de nós (labels)
-   Tipos de relacionamentos
-   Propriedades
-   CREATE, MERGE, MATCH
-   UNWIND
-   Geração de dados sintéticos
-   Simulação de interações (LISTENED_TO)
-   Boas práticas básicas de Cypher

------------------------------------------------------------------------

# 🎵 Domínio do Problema

Simulamos uma plataforma de streaming musical contendo:

## 👤 Users

Propriedades: - userId - name - country - premium - createdAt

## 🎤 Artists

Propriedades: - artistId - name - popularity

## 💿 Albums

Propriedades: - albumId - name - releaseDate

## 🎧 Tracks

Propriedades: - trackId - name - popularity - danceability - energy -
valence - tempo

## 🎼 Genres

Propriedade: - name

------------------------------------------------------------------------

# 🔗 Relacionamentos Criados

-   (:Artist)-\[:RELEASED\]-\>(:Album)
-   (:Album)-\[:CONTAINS\]-\>(:Track)
-   (:Artist)-\[:PERFORMED\]-\>(:Track)
-   (:Artist)-\[:IN_GENRE\]-\>(:Genre)
-   (:User)-\[:LISTENED_TO\]-\>(:Track)

Propriedades do relacionamento LISTENED_TO:

-   times
-   skipRate
-   lastPlayed

------------------------------------------------------------------------

# 🏗️ Modelagem do Grafo

(User)-\[:LISTENED_TO\]-\>(Track)\<-\[:CONTAINS\]-(Album)\<-\[:RELEASED\]-(Artist)-\[:IN_GENRE\]-\>(Genre)

Esse modelo permite:

-   Recomendação baseada em similaridade
-   Análise de comportamento
-   Análise de popularidade
-   Clusterização por gênero

------------------------------------------------------------------------

# 🚀 Como Executar

## Pré-requisitos

-   Neo4j Desktop ou Neo4j Aura
-   Neo4j 4.x ou 5.x
-   Neo4j Browser

## Passos

1.  Criar um novo banco
2.  Abrir o Neo4j Browser
3.  Executar o script fornecido no projeto

O script: - Limpa a base - Cria nós - Cria relacionamentos - Simula
comportamento de usuários

------------------------------------------------------------------------

# 📊 Exemplos de Queries

## 🎧 Músicas mais ouvidas

``` cypher
MATCH (u:User)-[r:LISTENED_TO]->(t:Track)
RETURN t.name, sum(r.times) AS total
ORDER BY total DESC
```

## 🎤 Artistas mais populares

``` cypher
MATCH (a:Artist)
RETURN a.name, a.popularity
ORDER BY a.popularity DESC
```

## 🎼 Gêneros mais consumidos

``` cypher
MATCH (u:User)-[:LISTENED_TO]->(t:Track)<-[:PERFORMED]-(a:Artist)-[:IN_GENRE]->(g:Genre)
RETURN g.name, count(*) AS total
ORDER BY total DESC
```

------------------------------------------------------------------------

# 🧪 Possíveis Extensões

-   Sistema de recomendação colaborativa
-   Similaridade entre usuários
-   Similaridade entre músicas
-   Uso de Graph Data Science (GDS)
-   PageRank para artistas
-   Comunidades com Louvain
-   Node Similarity

------------------------------------------------------------------------

# 📌 Observações

-   Dados fictícios para fins didáticos
-   Não utiliza APOC
-   Compatível com Neo4j 4 e 5

------------------------------------------------------------------------

# 📖 Licença

Projeto com finalidade exclusivamente educacional.

# < / > Script

```cypher

// ==========================================
// LIMPAR BASE
// ==========================================
MATCH (n) DETACH DELETE n;


// ==========================================
// USERS
// ==========================================
CREATE (:User {userId:"u1",name:"Danilo",country:"BR",premium:true,createdAt:datetime()});
CREATE (:User {userId:"u2",name:"Marina",country:"BR",premium:false,createdAt:datetime()});
CREATE (:User {userId:"u3",name:"Lucas",country:"US",premium:true,createdAt:datetime()});
CREATE (:User {userId:"u4",name:"Ana",country:"UK",premium:true,createdAt:datetime()});
CREATE (:User {userId:"u5",name:"Carlos",country:"MX",premium:false,createdAt:datetime()});


// ==========================================
// GENRES
// ==========================================
UNWIND ["Pop","Rock","Hip Hop","R&B","Latin","K-Pop","Metal"] AS g
CREATE (:Genre {name:g});


// ==========================================
// ARTISTS + ALBUMS + TRACKS
// ==========================================
UNWIND [

{a:"Drake",al:"Scorpion",t:"God's Plan",g:"Hip Hop"},
{a:"The Weeknd",al:"After Hours",t:"Blinding Lights",g:"R&B"},
{a:"Dua Lipa",al:"Future Nostalgia",t:"Don't Start Now",g:"Pop"},
{a:"Arctic Monkeys",al:"AM",t:"Do I Wanna Know?",g:"Rock"},
{a:"Taylor Swift",al:"1989",t:"Blank Space",g:"Pop"},
{a:"Ed Sheeran",al:"Divide",t:"Shape of You",g:"Pop"},
{a:"Kendrick Lamar",al:"DAMN.",t:"HUMBLE.",g:"Hip Hop"},
{a:"Travis Scott",al:"Astroworld",t:"SICKO MODE",g:"Hip Hop"},
{a:"Billie Eilish",al:"When We All Fall Asleep, Where Do We Go?",t:"bad guy",g:"Pop"},
{a:"Bruno Mars",al:"24K Magic",t:"24K Magic",g:"Pop"},
{a:"Rihanna",al:"ANTI",t:"Work",g:"R&B"},
{a:"Adele",al:"25",t:"Hello",g:"Pop"},
{a:"Coldplay",al:"A Rush of Blood to the Head",t:"Clocks",g:"Rock"},
{a:"Imagine Dragons",al:"Evolve",t:"Believer",g:"Rock"},
{a:"Post Malone",al:"Hollywood's Bleeding",t:"Circles",g:"Hip Hop"},
{a:"Bad Bunny",al:"YHLQMDLG",t:"Safaera",g:"Latin"},
{a:"J Balvin",al:"Vibras",t:"Mi Gente",g:"Latin"},
{a:"Shakira",al:"Laundry Service",t:"Whenever, Wherever",g:"Latin"},
{a:"BTS",al:"Map of the Soul: 7",t:"ON",g:"K-Pop"},
{a:"BLACKPINK",al:"The Album",t:"How You Like That",g:"K-Pop"},
{a:"Linkin Park",al:"Hybrid Theory",t:"In the End",g:"Rock"},
{a:"Metallica",al:"Metallica",t:"Enter Sandman",g:"Metal"},
{a:"Eminem",al:"The Eminem Show",t:"Without Me",g:"Hip Hop"},
{a:"Jay-Z",al:"The Blueprint",t:"Izzo",g:"Hip Hop"},
{a:"Beyoncé",al:"Lemonade",t:"Formation",g:"R&B"},
{a:"Lady Gaga",al:"The Fame",t:"Poker Face",g:"Pop"},
{a:"The Beatles",al:"Abbey Road",t:"Come Together",g:"Rock"},
{a:"Queen",al:"A Night at the Opera",t:"Bohemian Rhapsody",g:"Rock"},
{a:"U2",al:"The Joshua Tree",t:"With or Without You",g:"Rock"},
{a:"Red Hot Chili Peppers",al:"Californication",t:"Californication",g:"Rock"}

] AS row

MATCH (genre:Genre {name: row.g})

CREATE (a:Artist {
  artistId: randomUUID(),
  name: row.a,
  popularity: toInteger(rand()*40)+60
})

CREATE (al:Album {
  albumId: randomUUID(),
  name: row.al,
  releaseDate: date("2010-01-01")
})

CREATE (t:Track {
  trackId: randomUUID(),
  name: row.t,
  popularity: toInteger(rand()*40)+60,
  danceability: rand(),
  energy: rand(),
  valence: rand(),
  tempo: toInteger(rand()*100)+80
})

CREATE (a)-[:RELEASED]->(al)
CREATE (al)-[:CONTAINS]->(t)
CREATE (a)-[:PERFORMED]->(t)
CREATE (a)-[:IN_GENRE]->(genre);


// ==========================================
// GERAR COMPORTAMENTO MASSIVO
// ==========================================
MATCH (u:User)
MATCH (t:Track)
WITH u, collect(t) AS tracks
WITH u, tracks, size(tracks) AS total
UNWIND range(1, 20) AS i
WITH u, tracks[toInteger(rand()*total)] AS randomTrack
MERGE (u)-[r:LISTENED_TO]->(randomTrack)
ON CREATE SET 
  r.times = toInteger(rand()*100)+1,
  r.skipRate = rand()*0.5,
  r.lastPlayed = datetime()
ON MATCH SET 
  r.times = r.times + 1;


```
