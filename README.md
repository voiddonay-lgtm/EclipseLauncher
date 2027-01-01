# Eclipse Launcher 1.15.2

Launcher Android para o jogo **Eclipse Ninja** (Flash via Ruffle).

## Como gerar o APK

### Opção 1 — GitHub Actions (recomendado)
1. Vá em **Actions** → **Gerar APK** → **Run workflow**
2. Baixe o artifact gerado

### Opção 2 — Localmente
```bash
# Precisa do Android SDK + Java 17
./gradlew assembleDebug
# APK sai em: app/build/outputs/apk/debug/
```

## Otimizações desta versão (1.15.2)

- Imagens reduzidas (fundo ~144 KB, ícone ~14 KB)
- Qualidade padrão = **LOW** (melhor performance nas batalhas)
- Loop de vigilância menos agressivo (5s quando já está jogando)
- `minifyEnabled` + `shrinkResources` no release
- `largeHeap=true` no Manifest
- Sem dependências externas desnecessárias
- Senha de assinatura **removida** do código (não versionar chave)

## Configurações importantes no app

Dentro do menu ☰:

- **Quality: LOW** → menor lag
- **Tamanho do jogo** → ajuste fino
- **Motor corrigido** → usa Ruffle local (se você colocar a pasta `assets/ruffle/`)

## Pasta assets/ruffle (opcional)

Se quiser usar o motor local, coloque os arquivos do Ruffle em:

```
app/src/main/assets/ruffle/
├── ruffle.js
├── *.wasm
└── ...
```

Sem essa pasta o app usa o Ruffle do servidor.

## Aviso importante sobre lag

O lag nas batalhas vem principalmente do **emulador Ruffle** rodando conteúdo Flash pesado.  
O launcher já está bem otimizado. Reduzir ainda mais o lag de forma significativa exigiria:

1. Otimizações no lado do servidor / arquivos SWF do jogo
2. Ou reescrever o jogo em outra tecnologia

## Versão
- versionCode: 32
- versionName: 1.15.2
