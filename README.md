# DataMind Weather

Previsão do tempo de cinco dias, com busca por cidade ou pela localização do aparelho.

![Previsão para Londres](docs/previsao.webp)

## O que faz

- Tempo agora: temperatura, sensação, umidade, vento e visibilidade.
- Previsão dos próximos cinco dias.
- Busca por cidade ou pelo GPS do aparelho.

## Tecnologias

Next.js 14, TypeScript, Tailwind CSS, Framer Motion e API OpenWeather.

## Como rodar

```bash
npm install
```

Crie um arquivo `.env.local` com a sua chave da [OpenWeather](https://openweathermap.org/api). Sem a chave, o app abre com dados de exemplo.

```
NEXT_PUBLIC_OPENWEATHER_KEY=
```

```bash
npm run dev
```

Abra http://localhost:3000.
