---
name: video-editing
description: "Produção e edição de vídeo para o TradersLAB: corte de clipes de lives/entrevistas em Shorts e Reels, legendagem automática com Whisper, scripts FFmpeg e moviepy, orientação para CapCut/DaVinci Resolve, e pipeline multi-plataforma (YouTube, Instagram, X). Use sempre que o usuário pedir: cortar vídeo, fazer Short, criar Reel, legendar vídeo, editar clipe, montar vídeo educacional, redimensionar vídeo, extrair trecho de live, pipeline de vídeo, thumbnail de vídeo, roteiro de vídeo curto, ou qualquer tarefa de produção audiovisual para redes sociais."
---

# Video Editing — Produção Audiovisual TradersLAB

Skill para transformar conteúdo bruto (lives, entrevistas, análises gravadas) em peças prontas para publicação nas redes do TradersLAB. Cobre desde o planejamento do corte até a entrega final com legenda, nos formatos corretos para cada plataforma.

---

## Filosofia

O conteúdo de vídeo do TradersLAB segue uma lógica de reaproveitamento inteligente: uma live de 1-2h gera múltiplos Shorts/Reels. Cada trecho deve funcionar sozinho, ter gancho forte nos primeiros 3 segundos, e entregar valor educacional claro. A identidade visual sempre leva a marca @traderslabpro.

---

## Pipeline de Produção

### 1. Identificação de Trechos (Clipping)

A partir de um vídeo longo (live, entrevista, gravação de tela), identificar os melhores momentos para corte:

**Critérios de seleção de trechos:**
- Insights de mercado com tese clara (ex: "o ciclo do boi está virando")
- Momentos de reação a dados ou notícias em tempo real
- Explicações didáticas autocontidas (conceito completo em 30-90s)
- Frases de impacto ou analogias memoráveis
- Debates ou discordâncias entre participantes

**Formato de saída do mapeamento:**

```
TRECHO 1: [título curto]
- Início: HH:MM:SS | Fim: HH:MM:SS
- Duração: XXs
- Plataforma ideal: YouTube Shorts / Instagram Reels / X
- Gancho: [frase de abertura que prende]
- Contexto: [por que esse trecho é relevante]
- CTA sugerido: [chamada para ação no final]

TRECHO 2: [título curto]
...
```

Quando o usuário fornecer uma transcrição ou timestamps, extrair automaticamente os melhores trechos usando esses critérios.

---

### 2. Especificações por Plataforma

Cada plataforma tem requisitos técnicos e de conteúdo distintos:

**YouTube Shorts**
- Resolução: 1080x1920 (9:16 vertical)
- Duração: até 60 segundos (ideal: 30-50s)
- Legendas: obrigatórias, estilo bold centralizado
- Thumbnail: gerada automaticamente pelo YT, mas título forte ajuda
- Hashtags: #TradersLAB #B3 #Trading + cashtags do ativo

**Instagram Reels**
- Resolução: 1080x1920 (9:16 vertical)
- Duração: até 90 segundos (ideal: 15-60s)
- Legendas: obrigatórias, posicionadas na metade inferior (zona segura acima dos controles)
- Capa: frame customizado ou imagem com título
- Caption: até 2200 caracteres, com #TradersLAB e hashtags de nicho

**X (Twitter) Vídeo**
- Resolução: 1280x720 (16:9 horizontal) ou 720x1280 (9:16 vertical)
- Duração: até 2:20 (ideal: 30-60s)
- Legendas: embutidas no vídeo (muitos assistem no mudo)
- Texto do post: curto, direto, com cashtags e #TradersLAB

**YouTube Longo (compilação/educacional)**
- Resolução: 1920x1080 (16:9)
- Duração: 5-20 minutos
- Thumbnail: customizada, alta resolução, texto legível
- Descrição: completa com timestamps, links e hashtags

---

### 3. Corte e Montagem

#### FFmpeg — Comandos Essenciais

Gerar comandos FFmpeg prontos para copiar e colar no terminal.

**Extrair trecho sem recodificação (rápido, sem perda):**
```bash
ffmpeg -i input.mp4 -ss HH:MM:SS -to HH:MM:SS -c copy output_trecho.mp4
```

**Extrair com recodificação (quando precisa mudar resolução/formato):**
```bash
ffmpeg -i input.mp4 -ss HH:MM:SS -to HH:MM:SS -vf "scale=1080:1920,setsar=1" -c:v libx264 -preset medium -crf 23 -c:a aac -b:a 128k output_vertical.mp4
```

**Converter horizontal (16:9) para vertical (9:16) com crop central:**
```bash
ffmpeg -i input_16x9.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:v libx264 -crf 23 -c:a aac output_9x16.mp4
```

**Converter horizontal para vertical com blur nas laterais (pillarbox):**
```bash
ffmpeg -i input_16x9.mp4 -filter_complex "[0:v]scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2[fg];[0:v]scale=1080:1920,boxblur=20[bg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:v libx264 -crf 23 -c:a aac output_blur_bg.mp4
```

**Concatenar múltiplos clipes:**
```bash
# Criar arquivo de lista
echo "file 'clip1.mp4'" > lista.txt
echo "file 'clip2.mp4'" >> lista.txt
echo "file 'clip3.mp4'" >> lista.txt

ffmpeg -f concat -safe 0 -i lista.txt -c copy output_compilado.mp4
```

**Adicionar texto/watermark:**
```bash
ffmpeg -i input.mp4 -vf "drawtext=text='@traderslabpro':fontcolor=white:fontsize=28:x=w-tw-20:y=h-th-20:shadowcolor=black:shadowx=2:shadowy=2" -c:v libx264 -crf 23 -c:a aac output_marca.mp4
```

**Extrair áudio para transcrição:**
```bash
ffmpeg -i input.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 audio_whisper.wav
```

---

#### Python (moviepy) — Edição Programática

Quando o workflow pede mais controle que FFmpeg puro:

```python
from moviepy.editor import VideoFileClip, TextClip, CompositeVideoClip, concatenate_videoclips

# Extrair trecho
video = VideoFileClip("live_completa.mp4")
trecho = video.subclip("00:15:30", "00:16:45")

# Redimensionar para vertical
trecho_vertical = trecho.resize(height=1920).crop(
    x_center=trecho.w/2, width=1080
)

# Adicionar watermark
watermark = TextClip(
    "@traderslabpro", fontsize=28, color='white',
    font='Arial-Bold', stroke_color='black', stroke_width=1
).set_position(('right', 'bottom')).set_duration(trecho_vertical.duration).margin(right=20, bottom=20, opacity=0)

final = CompositeVideoClip([trecho_vertical, watermark])
final.write_videofile("short_final.mp4", codec="libx264", audio_codec="aac", fps=30)
```

---

### 4. Legendagem Automática (Whisper)

Pipeline para gerar legendas com OpenAI Whisper:

```python
import whisper
import json

# Carregar modelo (usar 'medium' ou 'large-v3' para PT-BR)
model = whisper.load_model("medium")

# Transcrever com timestamps
result = model.transcribe(
    "audio_whisper.wav",
    language="pt",
    task="transcribe",
    word_timestamps=True
)

# Salvar como SRT
def to_srt(segments):
    srt = ""
    for i, seg in enumerate(segments, 1):
        start = format_timestamp(seg['start'])
        end = format_timestamp(seg['end'])
        text = seg['text'].strip()
        srt += f"{i}\n{start} --> {end}\n{text}\n\n"
    return srt

def format_timestamp(seconds):
    h = int(seconds // 3600)
    m = int((seconds % 3600) // 60)
    s = int(seconds % 60)
    ms = int((seconds % 1) * 1000)
    return f"{h:02d}:{m:02d}:{s:02d},{ms:03d}"

with open("legendas.srt", "w", encoding="utf-8") as f:
    f.write(to_srt(result['segments']))
```

**Embutir legenda no vídeo (hardcoded):**
```bash
ffmpeg -i video.mp4 -vf "subtitles=legendas.srt:force_style='FontSize=22,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2,Alignment=2,MarginV=60'" -c:v libx264 -crf 23 -c:a aac video_legendado.mp4
```

**Estilo de legenda TradersLAB (bold, centralizado, fundo semi-transparente):**
```
force_style='FontName=Arial,FontSize=24,Bold=1,PrimaryColour=&H00FFFFFF,BackColour=&H80000000,BorderStyle=4,Outline=0,Shadow=0,Alignment=2,MarginV=50'
```

---

### 5. Orientação para CapCut / DaVinci Resolve

Quando o usuário preferir edição manual, fornecer instruções passo a passo:

**CapCut (mobile/desktop):**
1. Importar o clipe extraído via FFmpeg
2. Aspecto: 9:16 para Shorts/Reels
3. Legendas: usar "Auto captions" (CapCut gera automaticamente em PT-BR)
4. Estilo de legenda: Bold, branco com contorno preto, centralizado embaixo
5. Adicionar logo TradersLAB como overlay no canto superior
6. Transição: corte seco (evitar transições "chamativas" que poluem)
7. Exportar: 1080x1920, 30fps, qualidade alta

**DaVinci Resolve (desktop, mais controle):**
1. Criar timeline 1080x1920 para vertical ou 1920x1080 para horizontal
2. Importar clipe e ajustar enquadramento na aba Edit
3. Legendas: importar .srt via File > Import > Subtitle
4. Na aba Fusion: adicionar watermark @traderslabpro
5. Color: aplicar LUT padrão TradersLAB se existir, ou ajuste básico de contraste
6. Na aba Deliver: exportar H.264, qualidade alta, bitrate 8-12 Mbps

---

### 6. Geração de Conteúdo Complementar

Para cada vídeo cortado, gerar automaticamente:

**Título otimizado (por plataforma):**
- YT Shorts: direto, com emoji, até 100 caracteres
- IG Reels: gancho + contexto, usar quebra de linha
- X: curto + cashtags + hashtag

**Exemplo:**
```
YT Short: "O ciclo do boi está VIRANDO? Análise completa BEEF3"
IG Reel: "O mercado de proteína animal está mudando.
Entenda por que BEEF3 pode ser a próxima oportunidade."
X: "O ciclo do boi está virando e $BEEF3 pode ser a grande beneficiada. Análise completa #TradersLAB"
```

**Descrição YouTube (para vídeos longos):**
```
[TÍTULO DO VÍDEO]

[Resumo em 2-3 linhas do conteúdo]

TIMESTAMPS:
00:00 - Introdução
01:30 - [Tópico 1]
05:45 - [Tópico 2]
...

Inscreva-se: [link]
Comunidade WhatsApp: [link]
Instagram: @traderslabpro

#TradersLAB #Trading #B3 #MercadoFinanceiro
```

---

## Workflows Prontos

### Workflow A: Live → Shorts/Reels (mais comum)

1. Receber vídeo da live ou transcrição com timestamps
2. Identificar 3-5 melhores trechos (usar critérios da Seção 1)
3. Para cada trecho:
   a. Gerar comando FFmpeg de corte
   b. Gerar comando de conversão para 9:16
   c. Extrair áudio e rodar Whisper para legendas
   d. Gerar comando de embutir legendas
   e. Gerar título + caption por plataforma
4. Entregar pacote completo por trecho

### Workflow B: Entrevista com Convidado → Conteúdo Multi-plataforma

1. Mapear momentos-chave da entrevista
2. Cortar 3-5 trechos do convidado (priorizar insights únicos)
3. Criar 1 compilação "highlights" (2-5 min) para YouTube
4. Gerar Shorts/Reels dos melhores momentos individuais
5. Preparar posts de divulgação para X e IG com menção ao convidado

### Workflow C: Vídeo Educacional com Análise Gráfica

1. Definir roteiro do conteúdo educacional (estrutura: gancho → contexto → análise → conclusão)
2. Listar os gráficos/telas que precisam ser gravados
3. Após gravação: cortar, ajustar ritmo, adicionar legendas
4. Gerar thumbnail com o gráfico principal + texto de chamada
5. Preparar descrição com timestamps

---

## Regras de Estilo TradersLAB

- Watermark "@traderslabpro" sempre no canto inferior direito
- Legendas: Arial Bold, branco, contorno preto, posição centralizada inferior
- Sem transições "fantasiosas" (corte seco é o padrão)
- Música de fundo: somente quando não há narração (e baixa, -20dB)
- Textos em tela sem traços/dashes (padrão TradersLAB)
- Hashtag #TradersLAB sempre presente
- Cashtags dos ativos mencionados (ex: $BEEF3, $PETR4)
- Tom: educativo, direto, sem enrolação
