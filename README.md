# Leroy Compass

Assistente com IA para quem está dentro de uma loja física da Leroy Merlin. O cliente descreve ou fotografa o que procura e descobre em qual corredor está; a equipe da loja acompanha pedidos de ajuda, estoque e clientes em um painel próprio.

**3º lugar no NEXT 2026, da FIAP.** Projeto acadêmico do FIAP Challenge 2026.

[Abrir o site](https://leroy-merlin.vercel.app)

![Página inicial do Leroy Compass](docs/telas/inicio.webp)

## Funcionalidades

**Cliente**

- Busca por descrição em linguagem natural ("parafuso para madeira molhada") ou por foto
- Mapa da loja com o corredor, o preço e o estoque de cada produto
- Projeto Guiado: a partir da reforma desejada, monta a lista de materiais em etapas
- Chat para dúvidas técnicas, comparador de produtos e calculadora de materiais
- Pedido de ajuda direto da página do produto e agendamento de visita

**Equipe da loja**

- Painel com métricas, alertas de estoque e atividades recentes
- Gestão de produtos, clientes e pedidos
- Atendimento dos chamados abertos pelos clientes

**Aplicativo Android**

- Busca por texto e câmera, leitura de QR Code e mapa da loja
- Lista de compras, projetos salvos e calculadora disponíveis sem internet

![Projeto Guiado](docs/telas/projeto-guiado.webp)

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Web e API | Next.js 16, React 18, TypeScript, Tailwind CSS |
| Aplicativo | React Native, Expo |
| Dados | Supabase (PostgreSQL) |
| IA | Google Gemini: busca semântica, visão computacional e chat |
| Testes | Vitest |

## Como executar

Requer Node.js 20.9 ou superior e uma chave do [Google Gemini](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/lucasakira3/LeroyMerlin.git
cd LeroyMerlin
npm install
cp .env.example .env.local   # preencha GEMINI_API_KEY
npm run dev
```

O site abre em http://localhost:3000 e o painel da equipe em http://localhost:3000/funcionario/login. O login exige o Supabase configurado; a senha digitada no primeiro acesso passa a ser a do painel. As demais variáveis estão explicadas em [.env.example](.env.example).

| Comando | O que faz |
| --- | --- |
| `npm test` | Roda os testes |
| `npm run build` | Gera a versão de produção |
| `npm run embeddings` | Recalcula os vetores da busca semântica (consome cota da API) |

Para o aplicativo, veja [mobile/README.md](mobile/README.md). Para publicar, veja o [guia de publicação](docs/mobile/PUBLICACAO.md).

## Equipe

Alan Carlos Bernardes de Lima, Fabrício Alves Magoga, João Vitor Benedet, Lucas Akira Teruya e Pedro Dalmas Batista e Souza.

Projeto sem vínculo comercial com a Leroy Merlin. Preços e estoque são demonstrativos.
