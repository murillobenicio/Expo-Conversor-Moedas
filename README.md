# Conversor de moedas

Aplicativo em React Native que consulta uma cotação na AwesomeAPI e converte o valor digitado entre duas moedas.

## Funcionalidades

- Seleção independente da moeda de origem e da moeda de destino entre BRL, USD, ARS, GBP, DOGE e BTC.
- Consulta do par escolhido pela internet. O cálculo usa o campo `high` devolvido pela API e exibe o resultado com duas casas decimais.
- Botão para limpar o formulário.

## Tecnologias

JavaScript, React Native, Expo SDK 49 e AwesomeAPI.

## Compatibilidade

**🟡 Depende de cliente compatível.** Expo SDK 49 (`~49.0.15` no manifesto e `49.0.17` no lockfile), React Native `0.72.6`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=16`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

O seletor de moedas usa `@react-native-picker/picker`. O cálculo lê `high` da AwesomeAPI. Com uma resposta simulada de 5 e entrada 10, a função retornou `50.00`. A disponibilidade da API e dos pares precisa ser testada separadamente.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Expo-Conversor-Moedas.git
cd Expo-Conversor-Moedas
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 49 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Teste USD → BRL com rede, depois um par indisponível. No Android, confirme também que os dois seletores abrem.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
