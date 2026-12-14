# Conversor de moedas

Aplicativo em React Native que consulta uma cotação na AwesomeAPI e converte o valor digitado entre duas moedas.

## Funcionalidades

- Seleção independente da moeda de origem e da moeda de destino entre BRL, USD, ARS, GBP, DOGE e BTC.
- Consulta do par escolhido pela internet. O cálculo usa o campo `high` devolvido pela API e exibe o resultado com duas casas decimais.
- Botão para limpar o formulário.

## Tecnologias

JavaScript, React Native, Expo SDK 49 e AwesomeAPI.

## Como executar

Com Node.js e npm instalados, execute no terminal:

```bash
git clone https://github.com/murillobenicio/Expo-Conversor-Moedas.git
cd Expo-Conversor-Moedas
npm ci
npm start
```

Abra o aplicativo em um ambiente compatível com o Expo SDK 49. Escolha duas moedas diferentes e informe um valor. A conversão depende da disponibilidade do par na API.
