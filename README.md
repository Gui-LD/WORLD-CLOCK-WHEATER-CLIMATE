# Relógio Mundial & Clima

Aplicação web em HTML, CSS e JavaScript puro (arquivo único) para acompanhar horários sincronizados por fuso horário IANA e condições meteorológicas em tempo real de capitais e regiões ao redor do mundo[cite: 1].

## Funcionalidades

* **Catálogo Global e Múltiplos Fusos:** Inclui cerca de 195 capitais mundiais soberanas, territórios notáveis e fusos regionais em países continentais (como Brasil, EUA, Canadá, Rússia, Austrália, México, Indonésia, Chile, Portugal, Espanha, Cazaquistão, RD Congo e Equador), com badges de identificação (**Capital** vs. **Fuso Regional**) e offset **UTC**[cite: 1].
* **Relógio IANA em Tempo Real:** Atualização a cada segundo via `Intl.DateTimeFormat`, exibindo data local, indicador de dia/noite e diferença de horário em relação ao dispositivo do usuário[cite: 1].
* **Clima Real via Open-Meteo:** Consulta temperatura atual, sensação térmica, condição climática (céu limpo, nublado, chuva, neve, trovoada) e velocidade do vento, com suporte a carregamento em lotes e fallback offline[cite: 1].
* **Diretório Explorável e Ordenação:** Modal **Explorar Diretório Global** com filtros por continente, aba para **Países com vários fusos**, adição em lote de todos os fusos de um país, busca instantânea sem acentos, atalhos rápidos e ordenação por nome, país, fuso horário ou temperatura[cite: 1].
* **Personalização e Persistência:** Alternância entre **°C / °F**, formato **24h / 12h**, modo **Escuro / Claro**, opção de **fixar favoritas no topo** e remoção de cards, tudo salvo automaticamente no `localStorage`[cite: 1].

## Como Usar

1. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (não requer servidor ou build).
2. Utilize a barra de busca ou os atalhos rápidos para adicionar cidades, ou abra **Explorar Todas** para navegar por continentes e países com múltiplos fusos[cite: 1].
3. Ajuste as preferências de unidade (**°C / °F**), formato de hora (**24h / 12h**), tema (**Claro / Escuro**) e ordenação diretamente na interface.

## Tecnologias e APIs

* **HTML5, CSS3 e JavaScript (Vanilla):** Interface responsiva e lógica de estado sem dependências externas[cite: 1, 3].
* **Intl.DateTimeFormat:** Formatação de data, hora e fusos horários IANA no navegador[cite: 1].
* **Open-Meteo API:** Dados meteorológicos atuais com fallback local em caso de indisponibilidade de rede[cite: 1].
* **localStorage:** Persistência das cidades selecionadas, favoritas e configurações visuais[cite: 1].
