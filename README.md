# Painel Analítico · Prof. Reginaldo Veras (PV/DF)

Painel de inteligência eleitoral (Business Intelligence) para a campanha 2026 do Deputado Federal **Reginaldo Veras** no Distrito Federal. Página estática, sem back-end, com dados oficiais embutidos.

## 🔗 Acesso

- **Produção:** _(preencher com a URL do GitHub Pages / Netlify após o deploy)_

## ✨ O que o painel traz

- **Geomarketing por Região Administrativa (RA):** votos oficiais de 2022, eleitorado, penetração e metas 2026, com filtragem cruzada (clique em uma RA e todo o painel reage).
- **Colégio eleitoral 2026:** eleitorado atual do DF (TRE-DF, jul/2026).
- **5 maiores zonas** e **5 territórios de menor votação** (fronteiras de expansão).
- **Radar de narrativas:** termômetro de rejeição, sentimento por pauta e sala de resposta rápida.
- **Projeção 2026 & Matriz SWOT reativa** + radar de perfis concorrentes.
- **Gerador de briefing de campo** (1 clique, formatado para WhatsApp).
- **Injeção de dados reais** via painel de configuração (cola um JSON no formato `DATASET_PADRAO`).
- **Tooltips explicativos** (ícone `?`) nos termos técnicos.
- Tema **dark premium**, responsivo, com navegação fixa e botão "voltar ao topo".

## 📁 Estrutura

```
.
├── index.html                 # o painel (renomeado de painel_reginaldo_veras.html)
├── assets/
│   └── reginaldo_veras.png     # foto do hero (necessária para a imagem aparecer)
└── README.md
```

> Sem a imagem em `assets/reginaldo_veras.png`, o painel funciona normalmente — apenas a foto do topo fica em branco.

## 🚀 Rodar localmente

Basta abrir o `index.html` no navegador. Para um ambiente idêntico ao de produção (recomendado para a cópia do briefing funcionar em qualquer navegador), sirva por HTTP:

```bash
# Python 3
python -m http.server 8000
# depois acesse http://localhost:8000
```

## 🌐 Deploy (GitHub Pages)

Após subir para o GitHub, ative em **Settings → Pages → Branch: `main` / root**. Em ~1 min o painel fica no ar em `https://SEU-USUARIO.github.io/painel-reginaldo-veras/`.

## 📊 Fontes de dados

- **TSE / TRE-DF** — Resultados 2022 (votação nominal por zona; total 54.557 votos).
- **TRE-DF** — Estatística do eleitorado (20/07/2026): 2.562.037 eleitores, 2.253.732 aptos, 94,4% com biometria.
- **Polijetro** — votos/eleitorado por seção (consolidação por RA).

> Dados de votos, eleitorado e penetração são **oficiais (2022)**. Metas 2026, quociente estimado, classificações estratégicas e números de sentimento/rejeição são **estratégicos/ilustrativos** e editáveis pelo painel de configuração.

## 🛠️ Tecnologia

HTML + CSS + JavaScript puro. Gráficos com [Chart.js](https://www.chartjs.org/) via CDN (requer conexão à internet). Nenhuma dependência de build.

---

_Produzido para o QG de Campanha · atualizado em jul/2026._
