# Biblioteca de Karaokê

Biblioteca pública para um site que lê os arquivos direto do GitHub, usando URLs `raw` e a API pública. Sem senha, sem Git LFS e com branch padrão `main`.

## Estrutura

Cada música fica em exatamente dois níveis de pasta: artista e álbum.

```
Artista/
  Álbum/
    01 - Título da Música.mp3
    01 - Título da Música.lrc
    cover.jpg
```

Exemplo:

```
Nova Base/
  Primeira Volta/
    01 - Acenda a Luz.mp3
    01 - Acenda a Luz.lrc
    02 - Mar de Verdade.mp3
    02 - Mar de Verdade.lrc
    03 - Cidade em Movimento.mp3
    03 - Cidade em Movimento.lrc
    cover.jpg
```

Regras aplicadas pelo site:

- A 1ª pasta é o artista e a 2ª é o álbum.
- Se a música estiver na raiz ou em apenas uma pasta, ela aparece como "Sem artista" / "Singles".
- Áudio, letra e capa precisam estar na mesma pasta.
- A letra é ligada ao áudio quando o nome do arquivo, sem extensão, é idêntico, ignorando maiúsculas e minúsculas. Exemplo: `01 - Como É Grande o Meu Amor.mp3` com `01 - Como É Grande o Meu Amor.lrc`.
- O título exibido vem do nome do arquivo com o número inicial removido. O padrão é `NN - Título`; o `NN - ` é descartado e o hífen fica no lugar.
- Capas reconhecidas: `cover`, `folder`, `front`, `album`, `artwork`, `art`, `capa` ou o mesmo nome do áudio. A capa deve ser quadrada, JPG e entre 600x600 e 1000x1000 pixels.
- Evite `#`, `?`, `%`, `&` e emojis nos nomes. Acentos e espaços são permitidos.
- Use o número da faixa no início do nome para manter a ordem do álbum.

## Áudio

Formatos aceitos: `mp3`, `wav`, `ogg`, `m4a` e `flac`. A prioridade é MP3 de 192 a 320 kbps, estéreo e 44,1 kHz, pela melhor compatibilidade com navegadores.

Os arquivos devem ser versões instrumentais ou de playback de karaokê, sem voz-guia, porque o site grava o microfone enquanto o áudio toca.

## Letra em LRC

O arquivo `.lrc` é obrigatório para pontuar. Deve estar em UTF-8, na mesma pasta e com o mesmo nome do áudio (sem extensão).

Cada linha cantada tem um timestamp no início no formato `[mm:ss.xx]`, sincronizado com o instrumental. O timestamp marca o começo da frase, não de cada palavra. A precisão esperada é de aproximadamente 0,1 s.

```text
[00:12.40]Primeira linha da letra
[00:16.80]Segunda linha da letra
```

Linhas puramente instrumentais devem ter o timestamp com texto vazio, por exemplo `[00:00.00]`.

Só são aceitos cabeçalhos `[ti:]`, `[ar:]` e `[al:]`, e todos são opcionais. Não inclua outros cabeçalhos.

A pontuação compara as palavras reconhecidas da fala com o texto de cada linha. Escreva exatamente o que é cantado: sem `(refrão)`, sem comentários e sem traduções. Se a música estiver em português, escreva a letra em português correto, com acentos.

## Conteúdo atual

O repositório começa com 5 faixas de demonstração originais, criadas para validar a estrutura, a leitura direta do GitHub e a sincronização das letras. Todas têm áudio instrumental gerado, letra original em português, capa quadrada de 600x600 e áudio MP3 de 192 kbps, 44,1 kHz, estéreo, com cerca de 34 segundos.

| Artista | Álbum | Faixa | Arquivo |
|---|---|---|---|
| Nova Base | Primeira Volta | 01 | `01 - Acenda a Luz` |
| Nova Base | Primeira Volta | 02 | `02 - Mar de Verdade` |
| Nova Base | Primeira Volta | 03 | `03 - Cidade em Movimento` |
| Maré | Noite Clara | 01 | `01 - Lua de Mel` |
| Maré | Noite Clara | 02 | `02 - Passo a Passo` |

As letras das faixas de demonstração são originais e foram escritas para este repositório. As capas também foram geradas localmente.

## Direitos

Só inclua músicas e instrumentais que você tenha direito de distribuir. Este repositório não hospeda gravações comerciais sem autorização. Ao adicionar uma faixa, confirme os direitos sobre a composição e sobre a gravação, inclusive quando for um instrumental.

## Como adicionar uma música

1. Crie a pasta `Artista/Álbum/`.
2. Salve o instrumental como `NN - Título da Música.mp3`.
3. Salve a letra como `NN - Título da Música.lrc`, no mesmo nome e na mesma pasta.
4. Adicione a capa como `cover.jpg` (ou outro nome reconhecido), quadrada, JPG, de 600x600 a 1000x1000.
5. Confira se o LRC está em UTF-8, se os timestamps começam no início de cada frase e se há uma linha vazia para trechos instrumentais.
6. Faça commit normal do arquivo. Não use Git LFS.

Cada arquivo deve ficar abaixo de 50 MB (o limite do GitHub é 100 MB). A ordem das faixas no álbum deve seguir os números iniciais dos nomes.