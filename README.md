## Player de Parceiros

Este documento contém as informações necessárias para o entendimento de como o comercial utilizar e disponibilizar o bloco publicidade de vídeo para os parceiros.

## 1. Script do Bloco de Vídeo
O bloco de vídeo será colocado na página dos parceiros através de um script, nesse script poderá ser colocada uma tag específica para a publicidade de vídeo disponibilizada pelo comercial.

### Exemplo de Script

```sh
<script type="module" src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
<cda-ad-player ad-hash="/124319096/external/ad_rule_samples"></cda-ad-player>
```

No atributo `ad-hash=` a equipe do comercial deve adicionar a tag referente a publicidade de vídeo configurada por eles.

### Customização de atributos

| Atributo          | Descrição            | Tipo | Valor Padrão | Obrigatório |
| ----------------- | -------------------- | ---- | ----------- | ---------- |
| `ad-hash`         | Hash da publicidade  | string | undefined | Sim |
| `custom-id`       | ID da publicidade    | string | undefined | Não |
| `custom-pos`      | Pos da publicidade   | string | undefined | Não |
| `position`        | Posicionamento do player. Caso centered, é necessário definir um container com position: relative  e aspect-ratio: 16/9 onde será renderizado o player.  | “centered” ou “default” | default | Não |

Exemplo com player centralizado, os estilos do container podem ser personalizados, desde que tenham position: relative e aspect-ratio: 16/9:

```sh
<body>
  <script type="module" src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
  <cda-ad-player ad-hash="/124319096/external/ad_rule_samples"></cda-ad-player>
</body>
```
## 2. Regras de exibição do bloco

> *No script precisa conseguir inserir um bloco de anúncio específico<br>
> *O bloco deve ser posicionado no lado inferior direito<br>
> *O vídeo deve iniciar com o autoplay mutado<br>
> *O bloco deve ter um botão fechar<br>
> *Caso não tenha publicidade, o bloco não deve ser exibido<br>
> *Ao finalizar o vídeo, o bloco deve ser fechado automaticamente<br>

## 3. Exibição do Bloco

### Desktop

![image](https://raw.githubusercontent.com/r7com/player_parceiros/refs/heads/main/image-20240827-221820.png)

### Mobile

![image](https://raw.githubusercontent.com/r7com/player_parceiros/refs/heads/main/image-20240827-222911.png)

### Exemplo de Aplicação
```sh
HTML
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página de Teste - Player de Vídeo</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            color: #333;
        }
        h1 {
            color: #111;
        }
        .player-wrapper {
            margin: 25px 0;
        }
    </style>

    
</head>
<body>
<!-- Scripts adicionados no inicio da tag <body> -->
    <script type="module" src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
    <script nomodule src="https://assets.r7.com/cda-ad-player/cda-ad-player/cda-ad-player.esm.js"></script>
        <article>
            <h1>Título Principal do Artigo de Teste</h1>

            <!-- Primeiro Player: Topo do texto (logo abaixo do título) -->
            <div class="player-wrapper" style="width: 500px; aspect-ratio: 16/9; position: relative;">
                <cda-ad-player ad-hash="/7542/teste1/adtech_r7" position="centered"></cda-ad-player>
            </div>

            <p>Este é o primeiro parágrafo de um texto fictício criado exclusivamente para testar a diagramação e o posicionamento do componente de vídeo na página. O objetivo é simular a leitura de uma matéria real ou postagem de blog, verificando como o layout se comporta com os elementos inseridos.</p>
            
            <p>Aqui temos o segundo parágrafo. Em uma estrutura comum de artigo, o conteúdo textual envolve os elementos multimídia para manter o engajamento do leitor. A proporção de 16 por 9 definida no estilo garante que o espaço do player seja reservado corretamente antes mesmo do carregamento completo do script.</p>

            <!-- Segundo Player: Meio do texto -->
            <div class="player-wrapper" style="width: 500px; aspect-ratio: 16/9; position: relative;">
                <cda-ad-player ad-hash="/7542/teste1/adtech_r7" position="centered"></cda-ad-player>
            </div>

            <p>Continuando a leitura após o segundo player de vídeo, este terceiro parágrafo retoma o fluxo do texto. É importante observar o espaçamento superior e inferior para garantir que o vídeo não fique colado nas linhas de texto, mantendo uma boa legibilidade.</p>

            <p>Por fim, este é o último parágrafo do documento de teste. Com essa estrutura básica em HTML5, você já pode validar o funcionamento dos módulos JavaScript e a renderização dos anúncios ou vídeos nos dois pontos solicitados.</p>
        </article>
            <!-- Terceiro Player: Canto -->
            <div class="player-wrapper" style="width: 500px; aspect-ratio: 16/9; position: relative;">
                <cda-ad-player ad-hash="/7542/teste1/adtech_r7"></cda-ad-player>
            </div>

</body>
</html>
```

