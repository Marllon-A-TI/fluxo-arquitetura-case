# ADR-005: Motor de automação de mídia em Python + FFmpeg

**Status:** Aceito · **Versão pública resumida** (sem detalhes internos)

## Contexto

Produzir vídeos curtos à mão, um por um, gera resultados inconsistentes: volume diferente entre vídeos, texto cortado nas bordas da tela e arquivos que uma plataforma recusa. Como desenvolvedor solo, eu precisava que essa produção fosse repetível e verificável, como um build.

## Decisão

Criar um motor em **Python** que orquestra o **FFmpeg** e trata cada vídeo como um artefato de build:

- **Áudio normalizado em -14 LUFS**, para manter o volume uniforme entre vídeos.
- **Zonas seguras:** textos e elementos importantes ficam longe das bordas, onde as interfaces das plataformas cobrem a imagem.
- **Validação quadro a quadro:** o resultado é conferido automaticamente antes de ser aceito.
- **Checagem automática de conformidade:** formato, duração e outros requisitos são verificados no fim do pipeline; um vídeo fora do padrão falha como um teste falha.

## Consequências

**Positivas**
- Cada vídeo sai com o mesmo padrão técnico, sem revisão manual de volume e enquadramento.
- Problemas aparecem no pipeline, não depois da publicação.

**Negativas / trade-offs**
- FFmpeg tem muitas opções e mensagens de erro pouco claras; o motor precisa de testes próprios para não regredir.
- Os requisitos de cada plataforma mudam com o tempo, e a checagem de conformidade precisa acompanhar.
