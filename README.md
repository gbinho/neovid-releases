# NeoVid

Editor de vídeo para Windows feito para **editar rápido no dia a dia** (vlogs, receitas, entrevistas, Reels e Shorts)
usando a placa de vídeo de ponta a ponta. Escrito em C++20, com Qt 6, FFmpeg e Direct3D 11.

![NeoVid](docs/neovid.png)

## Baixar

1. Abra a [última versão](../../releases/latest) e baixe o `NeoVid-…-portatil.zip`.
2. Extraia a pasta para **Documentos** ou para a **Área de Trabalho** (fora de "Arquivos de Programas", para o
   NeoVid conseguir se atualizar sozinho).
3. Abra `NeoVid.exe`. Não precisa instalar nada.

O programa não é assinado: se o Windows mostrar "O Windows protegeu o computador", clique em
**Mais informações › Executar assim mesmo**.

Na primeira vez, veja **Ajuda › Introdução ao NeoVid**: um resumo de cada parte do programa e de como usar.

### Requisitos

- Windows 10 ou 11, 64 bits, 8 GB de RAM ou mais.
- Qualquer GPU com DirectX 11: **NVIDIA** (a mais rápida: NVENC e RTX Video), **AMD Radeon** (inclusive as
  integradas dos Ryzen, exportando pelo AMF) ou **Intel**.
- Em notebooks, use proxies (menu Mídia) para vídeos 4K ou HEVC de celular.

### Atualizações

O NeoVid confere este repositório ao abrir. Quando há versão nova, mostra as novidades; **Atualizar agora**
baixa o pacote, confere o SHA-256, troca os arquivos e abre de novo. Projetos, configurações, sons e modelos de IA
não são tocados. Também dá para procurar em **Ajuda › Procurar atualizações**.

## Destaques

### Desempenho
- Decodificação e conversão de cor **na GPU** (D3D11), sem passar os quadros pela CPU.
- **Exportação direta da GPU para o NVENC**: H.264, HEVC e AV1 em 8 e 10 bits, gastando de 6 a 20 vezes menos CPU.
- Navegação rápida em vídeos de GOP longo: voltar quadro a quadro, arrastar o playhead e mudar a cor com o vídeo
  parado sem redecodificar.
- Cache de render e pré-render automático dos trechos pesados quando o vídeo está parado.
- Proxies automáticos para 4K e 10 bits, gerados na GPU integrada para não disputar a placa principal.
- Pipeline de 16 bits do decoder ao encoder, com **HDR (PQ e HLG)** e monitor HDR real.

### Edição
- Trilhas ilimitadas, vídeo e áudio vinculados, ripple, roll, slip e slide, edição de três pontos, ímã e marcadores.
- **Gestos de segurar e arrastar:** X apaga o trecho e junta o resto, S tira só os silêncios, A faz cortes J/L.
- Q/W aparam até o playhead, extrair e levantar trechos I/O, congelar quadro, velocidade e reverso, transições.
- **Ctrl+K** procura qualquer comando pelo nome; atalhos personalizáveis.
- Keyframes em qualquer ajuste, com curvas de suavização e movimentos prontos.
- Automáticos: tirar silêncios, zoom dinâmico nos cortes, dividir nas trocas de cena, reenquadrar para vertical
  seguindo o objeto e montagem rápida com música.

### Cor
- Página Cor em **nós**, como no DaVinci: rodas, curvas, qualificador, máscaras e scopes.
- Conversão de log de câmera (S-Log, D-Log M, V-Log…) e biblioteca de LUTs com miniaturas do seu próprio vídeo.
- **LUT criada a partir de uma imagem de referência.**
- Camadas de efeito com máscara: glow e difusão em luz linear, halação e bloom de película, desfoque radial,
  mosaico e chroma key.

### Áudio e sons
- Mixer com medidores, EQ de 10 bandas, redução de ruído e de zumbido, ducking automático da música.
- **Aba Sons:** efeitos sonoros e músicas sem copyright com busca, categorias, ordem por popularidade,
  prévia e inserção no playhead (Openverse, Freesound e Jamendo, só licenças de uso comercial). Vem com
  efeitos próprios gerados pelo NeoVid, e os créditos exigidos pelas licenças são gravados junto com o vídeo exportado.

### Legendas e IA local
- **Legendas automáticas com Whisper**, rodando no seu PC, sem nuvem.
- Legendas animadas palavra a palavra (estilo Reels/TikTok) e edição de estilo em lote.
- Editar o vídeo pelo texto da transcrição.
- Limpeza de voz (DeepFilterNet), separação de voz e fundo (Demucs), detecção de cenas (TransNetV2),
  recorte de pessoa e mapa de profundidade para máscaras e desfoque de lente.
- Rastreio de movimento: zoom e texto que acompanham um objeto.
- Os modelos não vêm no pacote: você baixa só os que quiser, dentro do programa.

### Projetos
- Tela de projetos com miniaturas, salvamento automático, recuperação após queda e histórico de versões.
- Salvamento atômico (um erro nunca deixa o projeto corrompido).
- Troca de timeline com outros editores (OpenTimelineIO `.otio`), legendas `.srt` e coleta de mídia para levar
  o projeto a outro PC.

## Licenças de terceiros

O NeoVid usa **Qt 6** (LGPL v3) e **FFmpeg** (build LGPL) como bibliotecas dinâmicas, além de outros componentes
listados no `THIRD_PARTY_NOTICES.md` que vai dentro do pacote. Os sons baixados pela aba Sons seguem a licença
de cada autor (CC0, CC BY ou CC BY-SA), mostrada no próprio programa.
