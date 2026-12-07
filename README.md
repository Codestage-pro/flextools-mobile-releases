<div align="center">

<img src="assets/banner.svg" alt="FlexTools Mobile — converta, baixe e edite" width="100%">

<br>

**O FlexTools no seu Android.** 🚀
<br>
Baixe vídeos, converta mídia e transforme PDFs, direto do celular.

<br>

[![Baixar a última versão](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Baixar_o_APK-b69cff?style=for-the-badge&labelColor=6d28d9)](https://github.com/Codestage-pro/flextools-mobile-releases/releases/latest)

[![Versão](https://img.shields.io/github/v/release/Codestage-pro/flextools-mobile-releases?include_prereleases&label=vers%C3%A3o&style=flat-square&color=b69cff)](https://github.com/Codestage-pro/flextools-mobile-releases/releases)
[![Downloads](https://img.shields.io/github/downloads/Codestage-pro/flextools-mobile-releases/total?style=flat-square&color=8b5cf6&label=downloads)](https://github.com/Codestage-pro/flextools-mobile-releases/releases)
[![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#-instalação)
[![SemVer](https://img.shields.io/badge/SemVer-2.0.0-6d28d9?style=flat-square)](https://semver.org/lang/pt-BR/)

[🌐 Site](https://codestage.pro) · [📋 Todas as versões](https://github.com/Codestage-pro/flextools-mobile-releases/releases) · [🐛 Reportar um problema](https://github.com/Codestage-pro/flextools-mobile-releases/issues)

</div>

---

> [!NOTE]
> **Em fase de testes.** O app está nas versões `0.x`: pode mudar bastante e as publicações saem marcadas como *pré-lançamento*. Este repositório existe **só para distribuir os APKs**; o código-fonte é privado.

## ✨ O que você faz com ele

| 🎬 **Mídia** | 📄 **PDF** | 🖼️ **Imagem** |
| --- | --- | --- |
| Baixe vídeos e áudios do **YouTube, TikTok, Instagram e Pinterest**, escolhendo a qualidade | **PDF → Word**, **PDF → Excel** e **PDF → imagens** (esta roda no seu aparelho) | Compressor, conversor, editor e removedor de fundo |
| Converta entre MP4, AVI, MOV, MKV, WEBM, MP3, WAV, AAC, OGG e FLAC | Seu documento de PDF → imagens **não sai do celular** | 🚧 *Em desenvolvimento* |

💡 **Dica:** viu um vídeo no YouTube, TikTok ou Instagram? Toque em **Compartilhar → FlexTools** e ele já abre com o vídeo carregado.

## 📱 Telas

<div align="center">

| Início | Baixador | PDF → imagens |
| :---: | :---: | :---: |
| <img src="assets/screenshots/home.png" width="230" alt="Tela inicial"> | <img src="assets/screenshots/downloader.png" width="230" alt="Baixador de mídia"> | <img src="assets/screenshots/pdf.png" width="230" alt="PDF para imagens"> |

</div>

## 📦 Instalação

1. Abra a [**última versão**](https://github.com/Codestage-pro/flextools-mobile-releases/releases/latest) no celular e baixe o arquivo `FlexTools-vX.Y.Z.apk`.
2. Abra o arquivo. Se o Android perguntar, **permita instalar apps de fontes desconhecidas** para o navegador (ou gerenciador de arquivos) que você usou.
3. Toque em **Instalar** e depois em **Abrir**. Pronto! 🎉

**Requisitos:** Android 7.0 ou superior.

<details>
<summary><b>🔐 Conferir se o arquivo é autêntico (opcional)</b></summary>

Cada versão publica o **SHA-256** do APK (no texto da release e no arquivo `.sha256`).

```bash
# Linux / macOS
sha256sum FlexTools-vX.Y.Z.apk

# Windows (PowerShell)
Get-FileHash .\FlexTools-vX.Y.Z.apk -Algorithm SHA256
```

O resultado precisa ser **idêntico** ao da release. Se quiser ir além, o APK é assinado: confira o certificado com `apksigner verify --print-certs FlexTools-vX.Y.Z.apk` — ele deve ser sempre o mesmo entre as versões.

</details>

## 🔄 Atualizando

Baixe o APK da versão nova e instale **por cima**: seus dados e configurações são mantidos. Como as versões são assinadas com a mesma chave, o Android aceita a atualização normalmente.

## ❓ Perguntas frequentes

<details>
<summary><b>Por que os arquivos "expiram"?</b></summary>
Por segurança e para economizar espaço, os arquivos preparados ficam no servidor por tempo limitado (alguns minutos). Depois disso, é só gerar de novo. Quando você salva na galeria, o arquivo é seu e fica no celular.
</details>

<details>
<summary><b>Meus PDFs ficam salvos em algum lugar?</b></summary>
Na conversão <b>PDF → imagens</b>, nada sai do aparelho. Em <b>PDF → Word/Excel</b> o arquivo é enviado ao servidor para converter e fica disponível só pelo tempo da expiração.
</details>

<details>
<summary><b>Encontrei um problema ou tenho uma ideia.</b></summary>
Abra uma <a href="https://github.com/Codestage-pro/flextools-mobile-releases/issues">issue</a> contando o que aconteceu, o modelo do celular e a versão do app.
</details>

## 📄 Licença

Os textos e as imagens deste repositório são [MIT](LICENSE) © Codestage.pro. O aplicativo FlexTools é distribuído **como está**, sem garantias; o código-fonte não é público.

## 🔗 Projeto FlexTools

🌐 [codestage.pro](https://codestage.pro) · feito por [**Codestage.pro**](https://codestage.pro)

<div align="center">

<sub>Feito com 💜 e um foguete.</sub>

</div>
